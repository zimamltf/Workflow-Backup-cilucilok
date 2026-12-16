# Web3, Wallet, and Smart Contract Security Reference

## Contents
1. Core contract controls
2. EVM and account-abstraction patterns
3. Starknet/Cairo patterns
4. Solana and other runtime patterns
5. DeFi protocol logic
6. Wallet, key, and transaction UX
7. Cross-chain, bridge, and messaging
8. Node, consensus, cryptography, and ZK
9. Safe Web3 validation

Use only where relevant; confirm the target chain, deployment, compiler/runtime, and program scope. Never test with funds or transactions that can affect users or markets unless the program explicitly provides a safe environment.

## 1. Core contract controls
- Access-control mistakes, missing owner/role checks, incorrect role administration, initialization/reinitialization, takeover, upgrade authorization, storage-layout collisions.
- Reentrancy (including cross-function/cross-contract), unsafe external calls, callback hooks, arbitrary call/delegatecall, selector confusion.
- Arithmetic overflow/underflow, precision/decimal mismatch, rounding direction, unit conversion, signedness, division-by-zero, bounds and truncation.
- Signature validation: wrong signer, domain separator, chain ID, contract address, nonce, deadline, replay, malleability, EIP-1271/contract-wallet handling.
- Checks-effects-interactions violations, state/accounting divergence, unhandled return values, token-return quirks, fee-on-transfer/rebasing behavior.
- Oracle manipulation/staleness, TWAP windows, price decimals, dependency assumptions, liquidation thresholds and stale collateral values.
- Denial of service through unbounded loops/storage growth, griefing, locked funds, pause/emergency controls and recovery failure.
- Events/storage/API discrepancies that affect security decisions, monitoring, or off-chain accounting.

## 2. EVM and account-abstraction patterns
- ERC-20/721/1155 allowance, permit, approval, callback, token-hook, receiver, and safe-transfer edge cases.
- Proxy/implementation initialization, upgrade authorization, beacon/facet/diamond routing, selector collisions, storage gaps and delegatecall context.
- Account abstraction: EntryPoint validation, nonce lanes, paymasters, bundler assumptions, validation/execution separation, signature aggregation, session keys, spending policies, recovery and guardian thresholds.
- Multisig/threshold logic, signer removal/addition, delayed revocation, stale approvals, replay protection and chain-specific signatures.
- CREATE/CREATE2 address assumptions, deployment front-running, deterministic deployment config, factory access control and initializer ordering.
- Flash-loan and composability risks only when a concrete protocol invariant can be violated; model the full transaction and safe state changes in a local fork.

## 3. Starknet and Cairo patterns
- Account validation/execute separation, `__validate__`/`__execute__` behavior, signer and session-key checks, nonce and chain-domain binding.
- Class declaration, class hash, upgrade, constructor/initializer ordering, factory deployment and first-caller ownership.
- Storage address/layout, felt252 range/encoding assumptions, integer conversions, signature packing, message hashing and replay domains.
- L1<->L2 messaging: sender/recipient/selector binding, replay, cancellation, finality, message ordering, payload parsing and failed-message recovery.
- Starknet token/call semantics, dispatcher and syscall boundaries, Cairo panic/error handling, library/delegate execution assumptions.
- Verify the exact deployed address, class hash, implementation, network, and read-only state before calling a code issue live. Compare SDK, UI, and contract parameter encoding.

## 4. Solana and other runtime patterns
- Solana account ownership, signer/writable flags, PDA seeds/bump, canonical bump validation, account substitution, duplicate accounts, initialization and close/re-init.
- Anchor constraints and unchecked accounts; account validation across CPI; token program selection; remaining accounts and privilege escalation.
- CosmWasm/Cosmos: sender/contract authorization, message validation, reply/submessage behavior, funds forwarding, migration/admin controls, denom and decimal assumptions.
- Sui/Move and object-capability chains: object ownership, shared-object access, capability leakage, transfer rules, package upgrades and type constraints.
- Bitcoin/UTXO/eUTXO systems: input/output value conservation, change outputs, script and sighash coverage, timelocks, PSBT review, asset/indexer assumptions, and transaction replacement/finality where in scope.
- Across runtimes, inspect authorization, object/account binding, replay domains, upgrade paths, serialization, and resource/gas limits.

## 5. DeFi protocol logic
- AMMs: invariant/fee math, reserve accounting, rounding, slippage/min-out, sandwich/oracle exposure, liquidity and callback behavior.
- Lending/borrowing: collateral valuation, LTV/health factor, interest accrual, liquidation, debt shares, bad debt, asset isolation and rounding.
- Vaults/yield/staking: share-price manipulation, deposit/withdraw ordering, rewards accounting, fee dilution, lockups, early exit and emergency withdrawal.
- Bridges: message authentication, validator/quorum assumptions, replay, nonce/order, decimal conversion, mint/burn accounting, pause/recovery.
- Derivatives/order books: margin, mark/index price, funding, order lifecycle, reduce-only/limit controls, liquidation and settlement.
- Governance: proposal thresholds, vote snapshots, quorum, timelocks, delegation, execution target/data, cancel/upgrade power.
- Claims/rewards/airdrops: Merkle proof/domain, duplicate claims, eligibility snapshots, expiry, rounding, replay and recipient binding.

## 6. Wallet, key, and transaction UX
- Seed/private-key/keystore storage, export/recovery, encrypted backups, biometric gating, clipboard/log leakage, phishing-resistant approval.
- Transaction display vs signed payload mismatch: chain, contract, recipient, selector, calldata, amount, token decimals, fee/gas, nonce, deadline.
- Address poisoning, blind signing, malicious dApp/deep link, network switching, token metadata trust, approval amount and revoke semantics.
- Wallet policy bypass: allowlists, spending caps, signer/session revocation, recovery delays, device linking, guardian/MFA and step-up.
- Test with disposable wallets and valueless test assets on approved local/test networks. Do not expose secrets or sign harmful live transactions.

## 7. Cross-chain, bridge, and messaging
- Chain/domain separation, replay, source/destination authentication, message finality, relayer/validator quorum, nonce ordering and duplicate execution.
- Token mapping/decimals, wrapped-asset accounting, liquidity, refund/timeout, cancellation, failed-message recovery, cross-domain ownership.
- Verify whether bridge is in scope and avoid sending live messages or assets; prefer local fork/testnet or formal trace/spec review.

## 8. Node, consensus, cryptography, and ZK
- Node/RPC trust: wrong-chain or stale responses, inconsistent providers, weak endpoint authentication, private-method exposure, transaction simulation mismatch, indexer lag, and unsafe reliance on one RPC source. Use read-only checks and compare independent approved sources.
- Consensus/finality: reorg assumptions, confirmation thresholds, validator/sequencer/relayer trust, equivocation/slashing paths, liveness, censorship, upgrade coordination, and bridge finality. Assess the in-scope component's assumptions; do not attack live consensus or validators.
- Cryptographic protocol use: domain separation, hash/encoding ambiguity, signature scheme and curve/subgroup checks, nonce lifecycle, key rotation, threshold aggregation, randomness source, replay boundaries, and constant-time/key-handling concerns where relevant.
- ZK circuits/provers/verifiers: public-input binding, missing constraints, range checks, witness soundness, verifier/circuit version mismatch, trusted-setup assumptions, proof replay, and upgrade/config parity. Use local test vectors or formal review; never claim a soundness break from a malformed test alone.
- Economic/system-level effects: MEV/order sequencing, oracle latency, governance capture, liquidity/withdrawal runs, liquidation cascades, incentive misalignment, and cross-protocol collateral assumptions. Model an invariant and impact; do not manipulate live markets.

## 9. Safe Web3 validation
- Start with code/spec/tests and read-only explorer/RPC queries. Confirm deployment and current state.
- Use invariants and property-based tests in local forks or testnets; assert before/after state and preserve a minimal reproduction.
- Never use mainnet funds, manipulate a live market, drain another wallet, access another user's data, or race a victim. If proving impact risks funds, submit existing evidence and request a program-provided test environment.
