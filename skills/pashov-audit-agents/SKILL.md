<!--
Source: Pashov Audit Group — https://github.com/pashov/skills (solidity-auditor)
Upstream commit eacfc09b36 (2026-10-21), fetched 2026-11-17.
Adapted for cilok's fleet: the transferable core (auditor SOP, shared scan rules,
judging gates, specialty roster) is carried here in our house format. NOT carried:
the Claude-Code orchestration plumbing (interactive pickers, scope.tsv assembler,
banner), the remote VERSION phone-home check (we never let a skill fetch-and-compare
itself from the network mid-audit), and writes into the audited repo.
Full upstream text remains the reference; per-specialty prompt files live upstream
under solidity-auditor/references/hacking-agents/.
-->

# Pashov audit agents — specialty decomposition, judging gates, auditor SOP

Use alongside `security-audit-methodology` (which stays primary). This skill adds three things our method lacked as named machinery: a **specialty roster** for splitting a contract audit across parallel hunters, a **four-gate judging pipeline** with numeric confidence, and a **lead-promotion** discipline so partial paths are neither dropped nor over-claimed.

## 1. Scope rules (what gets read)

- Default scan excludes dependency/build dirs (`node_modules/`, `lib/`, `artifacts/`, `cache/`, `out/`, `broadcast/`, `coverage/`, `typechain*/`) and non-production code (`interfaces/`, `mocks/`, `test/`, `*.t.sol`, `*Test*.sol`, `*Mock*.sol`).
- **Deploy scripts stay in scope.** `script/`, `deploy/`, `*.s.sol` set constructor arguments, hand over ownership, and seed state — they carry real bugs. Excluding a dependency is an argument about code you did not write; a deploy script is code the team wrote. (DarkNavy's contract-auditor excludes scripts by default — we follow Pashov here; deployment state is our init-state census surface.)
- A file named explicitly by the brief is always scanned, wherever it lives; the exclude pattern governs discovery, never an explicit request.

## 2. The specialty roster (splitting a hunt)

Instead of N identical hunters, split by specialty. Each hunter gets: the full in-scope source bundle, the SOP (§4), its specialty brief, and the shared rules (§3). The twelve Pashov specialties:

**Single-specialty hunters (9):** math-precision · access-control · economic-security · execution-trace · invariant · periphery · first-principles · asymmetry · boundary.

**Gap hunters (3):** numerical-gap · trust-gap · flow-gap. Gap hunters do not re-run a specialty; they hunt what the union of specialties structurally misses — the seams between specialties: numbers that cross contracts, trust assumptions nobody owned, flows that pass through three contracts so no single-specialty reader saw them whole.

Fleet mapping: on a small target, collapse to 3–4 briefs (always keep at least one gap hunter). On a conveyor, the gap-hunter brief is the natural second wave after specialty hunters report, fed with their findings list as "ground already walked" — later passes hunt new ground but still re-report a listed bug in full if they reach it again (silence reads as "nobody found this").

**Cross-scan memory labels.** When a lane is re-scanned, hand hunters the existing bug-class labels per `contract | function` and require label reuse: the same bug under a new word is remembered twice and recognised never. (Our methodology's root-cause fingerprints are the same idea; Pashov's addition is the controlled vocabulary per function.)

## 3. Shared scan rules

- **Cross-contract weaponization.** When you find a bug in one contract, search the pattern across every other contract in scope — by function name AND by code pattern. Finding native/ERC20 confusion in one `onRevert` means checking every `onRevert`. A missed repeat instance is an audit failure. (This is the source-level twin of our replication sweep.)
- After scanning: escalate every finding to its worst exploitable variant (a DoS may hide fund theft), then revisit every function where you found something and attack its other branches.
- **Output shape.** FINDING = concrete, unguarded, exploitable path, and **every FINDING carries a `proof:` field** — concrete values, traces, or state sequences from the actual code. No proof → it is a LEAD, no exceptions. LEAD = real code smell with a partial path; default to LEAD over dropping. One vulnerability per item; same root cause = one item; different fixes needed = separate items. Each item carries a dedupe key `Contract | function | bug-class`.
- **Do not report:** admin-only functions doing admin things; standard DeFi tradeoffs (MEV, rounding dust, first-depositor with MINIMUM_LIQUIDITY); self-harm-only bugs; "admin can rug" without a concrete mechanism; linter/compiler issues, gas micro-opts, naming, NatSpec, missing events, centralization without an exploit path.
- **Report language.** The finding's description sentence is what ships; write it in plain technical English: one sentence, active voice, name who acts and what they get. The wording rule never touches the data (labels, keys, names, quoted code stay exact).

## 4. Senior auditor SOP (how to think, before pattern-matching)

Three tools, reached for by trigger — Feynman is always first:

1. **The Feynman test.** On opening any function/contract, explain what it does in plain words to someone who doesn't know Solidity. Where the explanation gets fuzzy — where you reach for jargon instead of meaning — you are papering over an assumption. That is where bugs hide. ("It transfers the fee" is not Feynman; "it picks up the protocol's commission off the user's payment and moves it to the treasury wallet — what if the payment is ETH and the function uses an ERC20 method?" is.)
2. **Socratic questioning.** For every line: why is this here, what does it assume, what happens if the assumption breaks? The first answer is usually a restatement; the real assumption is two or three "whys" deeper.
3. **Inversion.** Every clean path gets a backward pass: how would I make it NOT do what it's supposed to do? Read every check asking "what value slips past it?", every state update asking "what state am I in just before this?"

Posture split (matches our hunter/refuter design): the *hunter* amplifies — on reaching a bug conclusion, deepen the attack (chain it, find more victims, lower the precondition cost) and does NOT refute it. Refutation is a different agent's job (§5's gates, run by the validator).

## 5. Judging — four sequential gates (validator side)

Every candidate passes four gates in order. Fail any gate → rejected or demoted to LEAD; later gates are not evaluated for failed candidates. The validator is not defending the code; the job is to verify the claimed exploit actually fires end-to-end.

- **Gate 1 — Attack execution.** Trace the claimed path from caller to harm; read every guard/check/modifier on it. A specific guard that interrupts the exploit before harm (quoted and traced) → REJECT (or DEMOTE if a code smell remains). A speculative interruption ("probably wouldn't happen", "the deployer would set X") → clears.
- **Gate 2 — Reachability.** Prove the vulnerable state exists in a live deployment. Structurally impossible → REJECT. Requires privileged actions outside normal operation → DEMOTE. Achievable through normal usage or common token behaviours → clears.
- **Gate 3 — Trigger.** Only trusted roles can trigger → DEMOTE. Unprivileged actor triggers profitably → clears.
  **Admin-action rule (stricter):** if the harm requires the admin acting maliciously or against documented intent, REJECT outright — unless the candidate names a concrete **unprivileged amplifier**: (a) **race** — admin sets X mid-flow and an unprivileged user exploits the window; (b) **retroactive sweep** — an admin update rewrites a pending value already credited; (c) **asymmetric formula** — admin output chains into a formula an unprivileged actor profits from; (d) **access gap** — missing guard, tautological auth, or missing init guard (the access mechanism itself is the bug). No amplifier named → rejected; amplifier named → judge on that unprivileged path.
- **Gate 4 — Impact.** Self-harm only → REJECT. Dust-level, non-compounding → DEMOTE. Material loss to an identifiable victim → CONFIRMED.

**Confidence.** Start at 100; deduct: partial attack path −20, bounded non-compounding impact −15, requires specific (but achievable) state −10. ≥75 ships with description + fix; below 75, description only.

**Safe patterns (do not flag):** `unchecked` in 0.8+ (but verify the reasoning), explicit narrowing casts in 0.8+, MINIMUM_LIQUIDITY burn on first deposit, SafeERC20, `nonReentrant` (flag cross-contract attacks only), two-step admin transfer, consistent protocol-favouring rounding unless compounding or zero-rounding. Implausible preconditions are a kill — but fee-on-transfer, rebasing, and blacklisting tokens ARE plausible for contracts accepting arbitrary tokens.

**Lead promotion (before finalizing).** Promote a LEAD to FINDING when: (a) **cross-contract echo** — the same root cause is a confirmed FINDING in one contract and the identical pattern appears in another; (b) **multi-agent convergence** — 2+ hunters flagged the same area and the lead was demoted, not rejected (promote at confidence 75); (c) **partial-path completion** — the only weakness is an incomplete trace but the path is reachable and unguarded (promote at 75, description only, no fix block — the trace it would fix was never completed).
