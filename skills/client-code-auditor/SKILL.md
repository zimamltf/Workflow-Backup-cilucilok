<!--
Source: DarkNavySecurity/web3-skills — https://github.com/DarkNavySecurity/web3-skills
(client-auditor), upstream commit 2d00159558 (2026-07-21), fetched 2026-11-17.
Adapted for cilok's fleet: phase discipline, verification-queue model, and the four
depth lenses (carried in full — they are short question sets) are kept; the upstream
remote VERSION check is NOT carried (no phone-home in fleet skills), and artifact
layout is mapped to our FINDINGS conventions. Upstream references (patterns,
heuristics, judging, adversarial-review, agent prompts) remain the deep reference.
Sibling upstream skill contract-auditor was vetted and not installed — its
orchestration overlaps pashov-audit-agents, which we adopted instead.
-->

# Client code auditor — blockchain clients, consensus, and node codebases (Go/Rust/C++)

Use for execution/consensus clients, node software, P2P/consensus/RPC code, and bridge components — the lanes where the EVM contract method doesn't reach (e.g. bera-reth/beacon-kit, Neo core, ZKsync OS, Cosmos SDK chains). Contract lanes use the main methodology instead.

## Phase discipline (gated, never silently continuous)

1. **Start** — setup, recon (1 recon pass), hunt drafts (2–5 hunters split by subsystem), optional cross-subsystem pass, promotion of drafts to canonical findings, coverage statement. Stops at the inventory gate. Depth lenses do NOT run here.
2. **Verify** — build a verification queue from the findings' frontmatter; a fresh verifier works the queue and edits each finding in place (verification fields in frontmatter + a Verification section in the body). With `deep`: additionally run the four depth lenses (§ below) + an adversarial review pass. Stops at the verify gate.
3. **Report** — formatting only. Reads findings, inventory, queue, coverage, adversarial review; writes the report. Runs no tests, no PoCs, no re-checks — a report phase that discovers something new has failed its gate; the item goes back to Verify.

Fleet mapping: Start = our hunt + coverage ledger; Verify = refutation phase with the queue discipline (every candidate gets a queue row; no candidate is "checked" by vibes); Report = submission drafting. The phase gates are the point: do not let a single worker drift from hunting into self-verifying into drafting in one pass.

## Context discipline

- The coordinator does not read source or finding bodies during routine orchestration; it works from frontmatter, inventories, and counts (grep/head/awk summaries). Source is hunter/verifier input. This keeps the coordinator's context for decisions and prevents summary-drift (the Twyne lesson, applied to client lanes).
- Every phase leaves a progress artifact as its first action; an agent that has not written its progress file has not started.
- Each finding is one file; refuted findings move to a false-positives area with the refutation kept — never deleted.

## Depth lenses (run on Verify-deep; also usable as hunt prompts per subsystem)

**Consensus invariant** — consensus, finality, fork choice, validator lifecycle, slashing, block production, state-transition determinism:
- Can two honest nodes accept different canonical state from the same inputs?
- Are fork-choice tie-breakers deterministic across platforms, map iteration, time, randomness, or local DB order?
- Are block/header/proposal validation checks identical across admission, gossip, execution, and finalization?
- Can validator set, stake, epoch, or slashing state be read before the update that should define it?
- Are equivocation, duplicate-vote, replay, and late-message rules consistent across forks and restarts?
- Do hardfork / protocol-version gates activate at the same height/time in all paths?

**Memory & concurrency** — unsafe Rust, C/C++, FFI, raw buffers, locks, async tasks, shared caches, cancellation:
- Can attacker-controlled lengths/offsets/counts reach unchecked indexing, pointer arithmetic, casts, shifts, or allocation?
- Are unsafe blocks justified by invariants actually enforced at all call sites?
- Do FFI boundaries validate ownership, lifetime, alignment, nullability, thread-safety?
- Can locks be acquired in inconsistent order or held across await/blocking calls?
- Can cancellation, timeout, or disconnect leave shared state half-updated?
- Are caches/maps protected consistently across reads and writes, including callbacks and background tasks?

**Network surface** — P2P, gossip, peer scoring, mempool admission, RPC-to-network bridges, codecs, asymmetric DoS:
- Can a low-cost peer message force high CPU, memory, disk, DB, signature, or decompression work?
- Are size, nesting-depth, collection-length, and recursion limits enforced *before* allocation or expensive validation?
- Can peer scoring/reputation/ban/backoff be manipulated to eclipse honest peers or preserve malicious ones?
- Does RPC expose a path into mempool, broadcast, consensus state, or expensive queries without equivalent limits?
- Are per-peer, global, and per-resource rate limits coherent, or can an attacker shard across peers/IPs/topics?
- Can invalid messages poison caches, queues, bloom filters, request maps, or dedup state?

**State & resource accounting** — state transitions, DB transactions, queues, mempool identity, replay protection, resource charging, fee accounting, cleanup, crash consistency:
- Does the system charge/reserve resources before expensive work and release them on every failure path?
- Are DB writes atomic across state, indexes, caches, receipts, event logs, and rollback metadata?
- Can replay identity differ across mempool, execution, consensus, bridge, or restart paths?
- Can queues, pending maps, retries, snapshots, or orphan pools grow without bounded cleanup?
- Are fee/refund/reward calculations deterministic, overflow-safe, and rounded in the intended direction?
- Can crash, cancellation, or partial commit leave state that later bypasses validation?

## Fleet notes

- Pair with `property-based-testing` (proptest/rapid fit Go/Rust client code) for state-machine properties, and with `differential-review` for client version upgrades (release diffs are where consensus splits hide).
- Severity ceilings from the trust model apply: a finding whose trigger is a trusted role's normal action is capped before it is queued (Pashov Gate 3 / admin-amplifier rule applies unchanged).
