<!--
Provenance: HOUSE-AUTHORED by cilok's fleet, 2026-11-17 — not from GitHub.
Distilled from the GMX NV-1 refutation (gmx-core/FINDINGS.md §12, incl. the §12.4
method rule), the Zenlink generation proof (zenlink/FINDINGS.md §11), and the fleet's
standing pipeline discipline. Written because the 2026-11-17 GitHub skill intake found
no external skill covering liveness/generation verification; the main agent may later
fold these checks into security-audit-methodology.
-->

# Live-path verification — prove the live execution path before auditing its config

The failure this skill exists to prevent: an exhaustive, control-passing audit of a configuration that the live system no longer uses. Existence on-chain plus matching bytecode size is **not** liveness. A superseded handler/oracle generation keeps its config, its code, and its plausible zero/non-zero reads — namespaced keys make a stale read internally consistent and invisible to controls read under the same wrong namespace.

Run this skill BEFORE any config census, init-state census, or "X is (not) configured" claim on a handler-based protocol, and before grading any candidate whose premise is a configuration value.

## 1. Anchor the live execution path from execution evidence

1. Pick the flow the candidate concerns (liquidation, swap, borrow, claim, bridge-out, …).
2. From an indexer or raw logs, list the executions of that flow in the **last 7 days** (30 days if the flow is rare): which contract address received/executed them, which selector, success rate. Indexer discipline in §3.
3. The contract that executed the flow recently is the **live executor**. Only now read configuration — and read it under the live executor's namespace (§2).
4. Cross-check the deployment records (repo deployment JSONs, docs, explorer "official" lists) against the live executor. **Records lag the operated system**: if they disagree, the chain wins and the disagreement itself is recorded in FINDINGS (it is a Kunci Ibu signal, and it may matter for scope questions at filing time — e.g. a program's scope table listing a superseded handler generation).
5. If the flow has had NO executions in the window, that is a fact to state, not a gap to paper over: the candidate's premise then rests on config alone and must be labelled as such (dormant-path findings grade differently — cf. Granite's dormant borrow flag).

## 2. Namespaced-config rule

Any config key namespaced by another contract's address (per-oracle provider assignments, per-handler settings, per-market parameters keyed by a registry entry) must be read with the namespace taken **from the live executor** (e.g. `liveHandler.oracle()`), never from deployment records alone. Controls must include: the same key under the live namespace (the claim), the same key under the recorded/superseded namespace (explains stale reads), and a known-answer control under the live namespace (a token/market whose assignment is independently certain). A batch whose controls are all read under one namespace cannot detect that the namespace itself is wrong.

## 3. Indexer / event recon discipline

- Indexers are a discovery instrument, not evidence. **Every load-bearing row gets verified against raw RPC**: receipt status + the transaction input decoded. (GMX: 8/8 sampled liquidation rows verified on-chain, one fully decoded, before the verdict moved.)
- Server-side indexer filters can **silently false-negative** (the GMX squid's address filters returned empty for both checksummed and lowercase forms). Bucket client-side from an unfiltered or broadly-filtered pull; never conclude "no events" from a filtered query alone.
- Mind indexer type quirks (block numbers returned as strings must be int-cast before sorting — a first-run sort bug hid the most recent rows).
- A reverted execution emits no success event: absence of failure records in an event scan is expected, so argue from **positive** execution counts, not from absence.
- Explorer availability varies by egress (some are bot-walled from fleet boxes); the working route is indexer + raw-RPC verification, with a neutral-egress control before declaring any route dead.

## 4. Generation matching (deployed vs source)

When claiming "deployed code == source at commit X" (or the reverse — a divergence candidate):

1. Compile the source with the **deployment-era dependency pin** — the lockfile as of the deployment commit, not HEAD's. (Zenlink: OZ 4.6.0 from the deployment-era `yarn.lock`, not HEAD's 4.7.1; with the wrong pin the byte-diff is noise.)
2. Byte-diff deployed runtime vs compiled runtime. Diffs confined to the **CBOR metadata ranges** (tail of the runtime) are compilation metadata, not logic divergence. A `pairCodeHash` / code-hash mismatch is **not** divergence until a byte-diff shows diffs outside the metadata ranges.
3. Record per instance: compiler version, source-verification status, the pin used, diff byte count and ranges. Pre-0.8 or unverified code holding value is read first (methodology 13(b)).

## 5. Claim-carrying value discipline (applies to every read in this skill)

- A value that carries a claim gets a **fresh block-pinned re-read with a known-answer control in the same batch** before it ships. Contradictory reads are evidence, not noise — investigate, don't average.
- Per-item RPC errors poison a batch read rather than reading as empty; a single-route empty read is no-evidence, never state.
- A "0" claim must name its instrument and id space: a zero for a value never present in the measuring instrument's id space is no-evidence regardless of how careful the surrounding pass was (the GMX §10.6 lesson).
