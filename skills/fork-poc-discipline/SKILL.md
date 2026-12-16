<!--
Source: cholakovvv/foundry-poc-mainnet-fork — https://github.com/cholakovvv/foundry-poc-mainnet-fork
Upstream commit e02ebcb75d (2026-04-23), fetched 2026-11-17.
Adapted for cilok's fleet: the classification, real-contracts, end-to-end and
proof-shape rules are carried in full substance; upstream style/logging rules are
summarised (our FINDINGS format governs presentation). Our fork-PoC standard already
required deployed code + discriminating controls; this skill adds the (a)/(b)/(a+b)
classification, the reading-order anti-anchoring rule, and the no-pipeline-shortcut
rules that were previously only implicit.
-->

# Fork PoC discipline — a passing test must prove the vulnerability end-to-end

Use when writing a Foundry PoC against real deployed contracts on a forked EVM network. One test file; its passing must prove the finding end-to-end: from the action that first triggers the vulnerable state, through every on-chain step, to the final realized impact. Not for local-state-only PoCs, fuzz/invariant harnesses, or non-EVM chains.

## Reading order (mandatory, anti-anchoring)

Read the finding description to completion **before** reading anything else — in particular, do not read any existing file in the PoC directory until the finding is classified and the causal chain is written out. An existing PoC file with the planned output name is untrusted until your own classification is complete: stale PoCs encode causal-chain choices that may violate these rules, and reading one first anchors your structure to it. Reference tests may be read later, for surface style only — never imitate their fork block, starting actor, or causal-chain structure without independently verifying the match.

## Required inputs (stop and ask if missing)

1. Vulnerability description: root cause, attack path, impact (full finding, not a summary).
2. Chain (name or ID) — never assume "mainnet" means Ethereum.
3. Fork target: `latest`, a specific block number, or a timestamp (convert timestamps to blocks yourself via the chain's block-time evidence; do not guess a block).
4. Real deployed addresses for every contract in the attack path, labelled by role.
Optional: RPC URL (for pinned blocks the RPC must serve archive state; if one public endpoint returns "historical state not available", try another before declaring a blocker), severity (for Low/Info, warn that a PoC may not be warranted before spending the effort).

## Hard rules

**R1 — Foundry only.** Even if the target repo uses Hardhat/Truffle, the PoC is a standalone Foundry file.

**R2 — Real contracts only.** Every contract the test interacts with is a real deployed address, bound at the top of the file as a `constant`. No mocks, no minimal reimplementations, no stubbed interfaces that diverge from deployed bytecode. Interfaces written in the test contain only the signatures actually called, matching the deployed contract exactly. If a contract required by the path is not deployed on the target chain, stop and state the blocker — do not fabricate a workaround. Test-only actors (`makeAddr`) are expected; protocol contracts, tokens, oracles, governance, admins are always real.

**R3 — Fork is mandatory.** First statement in `setUp()` is `vm.createSelectFork(...)` at the specified block (or `latest`). State is read from the fork, never constructed locally.

**R4 — Classify before writing, state it out loud.** Every finding is one of:
- **(a) Frozen historical impact** — a one-time bad state that already exists on-chain, reached by a past action that cannot be re-executed (block progression, a completed vote/migration). Severity comes entirely from the existing frozen state. Forking at the post-vulnerable state is correct.
- **(b) Forward-looking risk** — the vulnerable state is a pattern that keeps producing new instances as normal operations run. The PoC must reproduce the chain that produces a *new* instance, starting from an actor currently in the safe state. Replaying a past instance is insufficient.
- **(a+b) Both** — the primary test reproduces the forward-looking chain (b); a secondary assertion may reference existing impacted value (a) as additional evidence.
Signals for (b): "currently at risk", "will freeze", "any X that does Y", tables of live entities with affected-vs-unaffected counts, anything about future/new actors. When in doubt default to (b)/(a+b) unless the finding says the pattern is patched.
Before writing code, state: "This finding is category (a)/(b)/(a+b) because [signal]. I will start the test from [actor] at [fork block] where they are still in the safe state and perform [steps]." A PoC written without the classification statement is a rule violation even if the code is otherwise correct.

**R5 — End-to-end execution, no skipped steps.** If the causal chain is A → B → C → impact, the test performs A, then B, then C, then shows impact — each step through the real contract that performs it on-chain, with the caller that performs it on-chain. The first-triggering action is not always an attacker call: it may be a normal user action, a scheduled protocol operation (keeper, liquidation, oracle update), or a governance/privileged call. Off-chain signed messages are legitimate setup: `vm.sign` with a test key is allowed when the key's holder was granted the corresponding on-chain role through a real privileged call earlier in the test — not by pranking the role. **End at realized impact:** theft → funds in the attacker's address; freeze → the next legitimate extraction attempt reverts at the point it should have worked; DoS → the next legitimate call reverts/returns zero; privilege escalation → the escalated permission exercised to do something previously impossible.

**Proof shapes by impact type:**
- *Theft:* `assertGt(attackerBalAfter, attackerBalBefore)` with the before-balance recorded before the exploit path (or `assertGt(stolen, depositedOrPrincipal)` when the attacker deposited first). Intermediate share/ownership assertions help but never suffice.
- *Pool drain:* attacker-gain assertion + pool balance of the stolen token dropped to near-zero (`assertLe(poolBalAfter, poolBalBefore / 50)` or similar).
- *Freeze:* attempt the action that should succeed, at the point it should, and prove it reverts or returns a wrong value; quantify the frozen value.
- *DoS:* the next legitimate call reverts or returns zero when it should succeed — attempted and shown.
- *Access control:* the unauthorized caller executes the previously gated action; proof is the state change/event, not a balance delta.
No `vm.expectRevert` in the core proof of a theft- or drain-shape finding — the successful execution IS the bug.

**R6 — No shortcutting protocol pipelines.** When funds move through a pipeline (liquidation, yield distribution, rebalancing, swap routing, oracle updates), route through the real pipeline, never inject at the last step. Allowed: `vm.deal` for attacker gas; `deal(token, attacker, …)` for starting capital the attacker could legitimately acquire; `vm.prank(user)` for a single legitimate action that real holder could perform. Not allowed: `deal(token, protocolContract, …)` followed by pranking an internal/whitelisted function on its behalf; pranking a privileged role to call a function when the bug is downstream of it (unless the role is not the subject and the upstream path is genuinely infeasible — then document the limitation in a comment above the prank); `vm.store` to place the protocol mid-chain. When the real pipeline is too heavy (live swap routes, cross-chain messages, timelock votes), state the limitation in one comment naming what is simulated and why full reproduction is infeasible — transparency about the gap, not a justification for skipping feasible work.

**R7 — Assertions encode the invariant.** Final assertions encode the realized end-state, not a midpoint. Prove theft/loss with before/after deltas, not absolute balances. Typed selectors for expected reverts (`Contract.ErrorName.selector`); string matching only when the target reverts with strings. Assertion messages are CI failure labels (two to five words), not sentences. One demonstration per invariant — a third iteration proving the same pattern is redundant. `setUp` sanity checks (decimals, whitelist status, pool's value token) are permitted to protect against fork drift; they are not proofs.

**R8 — Logging.** `console2.log` only for values that quantify impact or demonstrate state change, always label + value. Never status strings ("exploit successful"), never a log duplicating an adjacent assertion. A pure-logic bug proven by a revert correctly has zero logs.
