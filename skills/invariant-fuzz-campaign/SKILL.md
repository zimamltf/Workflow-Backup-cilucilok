<!--
Source: Pashov Audit Group — https://github.com/pashov/skills (fizz)
Upstream commit eacfc09b36 (2026-10-21), fetched 2026-11-17.
Adapted for cilok's fleet: carries fizz's invariant-discovery method (five discovery
personas + synthesizer), its property-generation discipline (ghost variables,
snapshots, delta properties, harness contracts), and tiered entry-point selection.
NOT carried: fizz's bundled Node scripts and browser picker UI (we write harnesses
by hand per target), and its x-ray acquisition protocol — one step of which clones
the upstream repo and installs a sibling skill mid-run; a skill that installs other
skills is a self-propagation pattern we do not adopt. Protocol understanding is
built by our own context pass instead.
Companion: ~/workspace/custom-skills/property-based-testing/SKILL.md (property
catalog, strength ordering, tautology/vacuity traps).
-->

# Invariant fuzz campaign — discovery personas, property generation, run discipline

Our methodology (point 13(c)) already mandates: 3–5 plain-English solvency invariants in the FINDINGS file before the deep pass, and at least one stateful fuzz run against them, recorded whether or not anything breaks. This skill is the *how* that mandate lacked: how to discover good invariants, turn them into executable properties, and structure the campaign.

Tools: Echidna / Medusa for invariant campaigns; Foundry invariant for quick campaigns and debugging; Foundry build for compilation. Run campaigns on a fleet box (Instabox/Kaggle), never by hand-waving a solver and calling the unit covered.

## 1. Invariant discovery — five personas, then a synthesizer

Run five independent discovery passes over the protocol understanding (deployment order, constructor meanings, post-deploy initialization, actor roles, approvals/liquidity preconditions, which external functions are real entry points vs plumbing). Each persona proposes candidate invariants from its own angle:

1. **Conservation auditor** — what must be conserved? Sum over actors of balances/shares/debt vs the contract's totals; assets in ≥ liabilities out; nothing minted from nothing. Hunts accumulative drift: totals that only ever move one way.
2. **Adversarial profit maximizer** — given the fuzzer's freedom (any actor, any order, dust-to-max amounts), where is free money? States an invariant per suspected extraction: "no sequence leaves an actor with more X than they put in, minus documented fees."
3. **Protocol-type specialist** — the invariant families standard for this protocol type (AMM: k monotonicity modulo fees, reserve/balance agreement; lending: collateral ratio soundness, interest index monotonicity; vault: share price can only be moved by yield or donation, never by a redeemer's own action; bridge: locked ≥ minted across chains).
4. **Roundtrip / rounding analyst** — every paired operation (deposit↔withdraw, mint↔burn, stake↔unstake, borrow↔repay) gets a roundtrip property: a roundtrip returns ≤ what went in, and the shortfall is bounded by documented rounding — biased to dust amounts (1–100 wei) and repeated operations, because the 2025–26 Criticals compounded at dust scale.
5. **State-transition mapper** — enumerate the state machine: which states exist, which transitions are legal, which values must be zero when their governing counter is zero, which cached/derived values must reset on full exit. Every illegal-or-stale transition is a property.

A **synthesizer** then merges the five lists: dedupe by root property (not wording), drop properties that restates the implementation (tautology — see property-based-testing), and rank by (value at risk if false) × (plausibility the code breaks it). The surviving list is written into the target's FINDINGS file as the invariant list, each with its persona of origin.

## 2. Entry-point selection — tiered handlers

- Build the handler set from the protocol understanding, not from the raw ABI: exclude internal-caller-only and contract-to-contract plumbing.
- **Primary tier:** core user flows (deposit, withdraw, mint, redeem, borrow, repay, swap, stake, unstake, claim, liquidate) — called frequently.
- **Secondary tier:** admin setters, config changes, pause/unpause, role grants, parameter tuning — group them behind a single dispatcher handler with an enum selector so they are exercised occasionally without dominating the call sequence. Secondary functions are where init/config bugs live; excluding them entirely is the classic campaign blind spot.
- Actors: at least one unprivileged actor, one actor with each common role, and an attacker actor that is never granted anything. Clamp amounts to what the actor legitimately holds (acquired through real flows), biased to dust and to max.

## 3. Property generation — ghosts, snapshots, delta properties

- **Ghost variables** track what the contract doesn't expose but a property needs: cumulative totals (`totalDeposited`, `totalWithdrawn`, `totalMinted`), counters, extremes. Add a ghost only if a property needs it. Wire ghost updates into handlers **after** the external call, so they execute only on success; for clamped handlers forwarding to unclamped ones, put ghost updates in the unclamped handler.
- **Snapshots** capture before/after state (actor balances, `totalSupply`, `totalAssets`, key protocol state) enabling **delta properties**: "the actor's balance decreased by exactly the deposit amount", "totalAssets changed by no more than the swapped amount + fee bound". Snapshot reads must not revert (try/catch). Add snapshots only to handlers with delta properties — they cost gas and slow the campaign.
- **Harness contracts** (inherit target + minimal getters) only when a property strictly needs private/internal state; prefer the public interface.
- Property functions assert with descriptive failure labels; a failure must shrink to a minimal call sequence before it is read as a candidate (a fuzzer counterexample is a LEAD until the sequence is understood and passes the candidate gate).

## 4. Campaign discipline (fleet rules)

- The campaign record goes in the FINDINGS file: tool + version, handler tiers, actor set, invariant list version, run length/seed corpus, result per property (held / broken + shrunk sequence). **A unit is not "covered" without this record** — including when nothing breaks.
- A broken property escalates immediately as a candidate-shaped interim report; it still needs the full gate (candidate gate + judging + refutation) before any severity is spoken.
- Hand-rolled invariant solvers are fuzzed with adversarial states (extreme imbalance, one side empty, dust, max), never line-read and called covered (methodology 13(c)).
- If tooling is missing on the box, record exactly what was attempted and what is missing — a blocked campaign is a named gap in the coverage ledger, not a silent skip.
