<!--
Source: awarexone/web3-bug-bounty-hunting-ai-skills — https://github.com/awarexone/web3-bug-bounty-hunting-ai-skills
Upstream commit cab844668f (2026-09-21), fetched 2026-11-17. Built, per its README,
from 2,749 Immunefi reports.
Adapted for cilok's fleet: the hunter checklists are carried; the upstream target
scorecard ("skip below $50K / score < 6") is NOT carried — it contradicts fleet
doctrine (pecah telur dulu: the first liquid payout beats a distant cap; anti-muluk:
size is not a gate). Target selection stays with WASIT + program-alive + free-channel
checks in bug_bounty_audit. Two upstream sibling files are installed verbatim as
references (see References). Other files in that repo were vetted and rejected —
see the 2026-11-17 intake report.
-->

# Web3 hunt checklists — mindset, attacker questions, recon, per-type attack surface

Use at the start of a smart-contract hunt and as a per-function sweep during it. Our methodology and lenses stay primary; these are the fast checklists that keep a hunt from skipping the boring questions that pay.

## 1. The validation template (before writing a line about any candidate)

```
I am an attacker. I will:
1. SETUP:   What do I need? (wallet, capital, any whitelisted permissions?)
2. CALL:    Exact transactions, exact order, exact function names
3. RESULT:  What do I end up with that I didn't start with?
4. COST:    Gas + capital + flash-loan fee + any other expense
5. DETECT:  Can anyone stop or reverse this?
6. NET ROI: I gained X at cost of Y. Is Y << X?
```
If steps 2 and 3 cannot be filled with specific function calls, it is not a real bug yet. Stop; move on. (This is the checklist form of our triad sentence, methodology 13(a).)

## 2. Ten attacker questions (ask for every external function)

1. What if `amount = 0`? Does anything revert or silently pass?
2. What if I call this function twice in the same block?
3. What if I call this before `initialize()` is called?
4. What if I front-run this transaction?
5. What if the external call fails? Does state get half-updated?
6. What if the token has fee-on-transfer? Does `amount received ≠ amount sent`?
7. What if I pass `address(0)` or a malicious contract as an address param?
8. What if I pass `type(uint256).max` as a numeric param?
9. Can I combine this with a flash loan? (Zero-cost capital changes the math.)
10. **Does a sibling function lack the same modifier this function has?** — the missing modifier on the sibling IS the bug (upstream attributes ~19% of Criticals to this shape; it is also our function-family comparison test).

## 3. Six triager counter-questions (try to kill your own candidate early)

1. Is there an upstream check I missed that actually prevents this?
2. Is this documented intended behaviour (whitepaper, NatSpec, design decision)?
3. Does exploitation require admin/privileged access? (Usually invalid if yes — unless a Pashov amplifier is named.)
4. Is the economic cost to exploit greater than the gain?
5. Was this flagged in a prior audit as acknowledged / risk accepted? (If yes, it is a Kunci Ibu v2 re-open target — variants and escalations only, never a plain re-file.)
6. Is the "sensitive" data already publicly visible to anyone in the web UI?
One YES = kill or re-scope. Move on. (The formal kill happens in refutation; this is the cheap early filter.)

## 4. Working rules

- **Inconsistency is proof.** If `functionA()` has a security check and `functionB()` doesn't, that asymmetry is itself reportable evidence — the check proves intent.
- **Depth over breadth; fast-reject discipline.** If ~5 minutes on one function produces no clear attack path, park it on a low-priority list and move to the next function. Most of hunting is fast rejection; deep dives are reserved for confirmed leads.
- **Acknowledged / partially-fixed findings are starting points.** For every prior audit finding note its status: Fixed → skip; Acknowledged/Risk-Accepted → hunt variants, escalations, related paths (with the Dup-Scout fence in mind); Partially Fixed → verify the fix closes ALL attack paths (see differential-review, fix-diff mode).

## 5. Recon checklist (before the deep review)

```
PROGRAM:  max bounty per severity · ALL in-scope contracts (name + address) ·
          out-of-scope list read · primacy-of-impact noted · launch date noted
AUDITS:   all audit reports downloaded · each finding statused (Fixed/Ack/Partial)
CODEBASE: clone + build passes · recent git log read · coverage run (untested
          functions = priority) · Slither/Aderyn high+critical noted
ARCHITECTURE: fund flow drawn · crown jewels identified (where value accumulates —
          that contract is highest priority) · external dependencies mapped ·
          ALL privileged roles found · proxy/upgrade pattern identified
SURFACE:  all external/public non-view functions listed · mint/burn located ·
          withdraw/emergency functions located · upgrade/migration located ·
          oracle dependencies found · signature/permit usage found ·
          cross-contract interactions mapped
```
Crown-jewels framing: ask "worst thing an attacker could do to users of this protocol?" and work backward from impact to code — steal deposits → withdrawal fns + transfer access control; mint infinite → mint fns + callers + checks; freeze all → emergency fns, timelocks, role assignments; steal rewards → distribution + distributor role + harvest fns.

## 6. Attack surface by protocol type (first-pass prompts)

- **DEX/AMM:** spot-price oracle use (flash-loan manipulable), rounding in pool math (1-wei attacks × flash swap), missing slippage protection, fee-on-transfer handling.
- **Lending:** collateral valuation (oracle → overborrow), liquidation logic (bad-debt creation, self-liquidation), interest accrual rounding direction, flash-loan collateral inflation cycle.
- **Vault/yield:** first-depositor share inflation (ERC4626), donation attack via direct `balanceOf` transfer, malicious strategy, reward accounting timing (enter/exit).
- **Bridge/cross-chain:** message replay (missing nonce/nullifier), signature replay (no chainId), validator-set manipulation, destination-execution reentrancy.
- **Staking/restaking:** reward distribution timing, slashing logic, role-never-granted permanent lock, withdrawal-queue multi-field desync.

## References (installed verbatim from the same upstream, attribution in each file)

- `reference/bug-classes.md` — the class library: per class, root-cause pattern, variants, grep patterns, kill signals, real paid examples (accounting desync, access control, incomplete code path, boundary conditions, oracle manipulation, and more).
- `reference/triage-report.md` — triage gate, severity matrix and downgrade triggers, report-writing formula and Immunefi template, and real paid examples dissected (Wormhole, ZeroLend, Alchemix, Yeet, Folks Finance, VeChain Stargate, Flare, Aurora).
