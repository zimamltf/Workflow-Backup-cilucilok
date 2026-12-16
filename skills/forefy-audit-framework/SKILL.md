<!--
Source: forefy/.context — https://github.com/forefy/.context
(skills/blockchain/smart-contract-audit), upstream commit 851b86e75d (2026-11-11),
fetched 2026-11-17.
Adapted for cilok's fleet: the framework's detection → layered-reading discipline and
its fv-* vulnerability-class taxonomy are carried here. The full fv-* card library
(hundreds of case files with code examples, mitigations, and real occurrences) stays
upstream and is read from the source repo when a lane needs a specific card — this
skill carries the index and the reading order, not a bulk copy. Upstream's output
scaffolding (.context/outputs, debug-log formats) is not carried; our FINDINGS
conventions govern artifacts.
-->

# Forefy audit framework — multi-chain class taxonomy + layered reading order

Use when a lane is **not** plain EVM Solidity: Vyper, Solana/Anchor, TON (FunC/Tact), Sui/Move — and as a class-index cross-check on EVM lanes. Our main methodology governs verdicts and evidence; this skill supplies the language-specific class map our EVM-centric references lack (our TON bundle work and Sui-adjacent lanes previously had no card library at all).

## Step 1 — Detect platform + protocol type before reading code

Platform: EVM Solidity · Vyper · Solana/Anchor (Rust) · TON (FunC/Tact) · Sui/Move · CosmWasm · other.
Protocol type: AMM/DEX · lending · derivatives/perps · yield/staking · bridge/cross-chain · NFT/gaming · governance/DAO · insurance.

## Step 2 — Layered reading order (per platform)

1. Load the **protocol-type context** for the detected type: bug classes mapped to that type's preconditions, detection heuristics, and historical exploit patterns.
2. For each class in play, read the matching **fv-\* class card**: theory, code examples, case files, mitigation patterns, real occurrences.
3. Apply the platform **quick-tricks** sheet throughout (compiler-version and language footguns first — e.g. Vyper compiler-version-specific reentrancy-lock behaviour and fixed-point division edges must be established before pattern claims; Move: abilities/capability pattern, PTB and shared-object concurrency, upgrade safety; TON: the async actor/message model changes every precondition — slippage, liquidation, and ordering assumptions from EVM do not transfer).

## The fv-* class index (upstream card names)

- **Solidity (fv-sol):** 1 reentrancy · 2 precision errors · 3 arithmetic errors · 4 bad access control · 5 logic errors · 6 unchecked returns · 7 proxy insecurities · 8 slippage · 9 unbounded loops · 10 oracle manipulation.
- **Vyper (fv-vyp):** 1 reentrancy · 2 integer overflow · 3 access control · 4 external calls · 5 timestamp dependencies · 6 weak randomness · 7 front-running · 8 division precision · 9 denial of service · 10 upgradeability.
- **Anchor/Solana (fv-anc):** 1 arithmetic operations · 2 signer checks · 3 account ownership validations · 4 PDA security · 5 cross-program invocation (CPI) · 6 error handling · 7 token operations · 8 system account validation · 9 type cosplay · 10 closing accounts · 11 state management · 13 program management. (Plus Token-2022 and compute-budget heuristics in the tricks sheet.)
- **TON (fv-ton):** 1 message handling · 2 access control · 3 arithmetic errors · 4 gas and storage · 5 async execution · 6 contract lifecycle · 7 token standards · 8 Tact language.
- **Move/Sui (fv-mov):** 1 object model · 2 access control · 3 upgrade safety · 4 shared objects / concurrency · 5 arithmetic errors · 6 token accounting · 8 advanced patterns. (Protocol contexts cover Pyth-on-Sui oracles, CLMM tick arithmetic and flash swaps, vault inflation, capability-based access, PTB flash stake, receipt duplication, UpgradeCap/AdminCap, ZK nullifiers.)

## Fleet notes

- A card is a *hunting prompt*, not evidence: anything a card suggests still passes our candidate gate, judging, and refutation unchanged.
- When a non-EVM lane closes, record in its FINDINGS which cards were consulted — the coverage ledger's attack-class axis comes from this index for non-EVM targets.
