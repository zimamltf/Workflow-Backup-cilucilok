<!--
Source: Trail of Bits — https://github.com/trailofbits/skills (plugins/fp-check),
upstream commit 149d7b21f4 (2026-11-12), fetched 2026-11-17.
Adapted for cilok's fleet: this is the checklist form of our refutation phase
(methodology point 3) — use it to structure the fresh-agent refutation of any
candidate, especially candidates produced by scanners, other agents, or prior lanes.
Upstream references (standard-verification.md, deep-verification.md, gate-reviews.md,
bug-class-verification.md, false-positive-patterns.md, evidence-templates.md)
remain the deep reference. Verdicts map to our vocabulary at the end.
-->

# False-positive check — verify a suspected bug before anyone believes it

Use when asked "is this real / exploitable / a false positive?" for a *specific* suspected bug. Not for hunting new bugs.

## Rationalizations to reject (if you catch yourself thinking one, stop)

| Rationalization | Why it's wrong | Required action |
|---|---|---|
| "Rapid analysis of the remaining bugs" | Every bug gets full verification | Verify the next bug through all phases |
| "This pattern looks dangerous, so it's a vulnerability" | Pattern recognition is not analysis | Complete data-flow tracing before any conclusion |
| "Skipping full verification for efficiency" | No partial analysis | Execute all steps of the chosen path |
| "The code looks unsafe, reporting without tracing" | Unsafe-looking code may have upstream validation | Trace the complete source→sink path |
| "Similar code was vulnerable elsewhere" | Each context has different validation, callers, protections | Verify this instance independently |
| "This is clearly critical" | Models are biased toward seeing bugs and overrating severity | Complete the devil's-advocate review; prove it with evidence |

## Step 0 — Restate the claim (half of false positives collapse here)

Restate the suspected bug in your own words, precisely. If you cannot, the claim is not yet verifiable — say what's missing. Document:

- Exact vulnerability claim; alleged root cause; supposed trigger; claimed impact.
- **Threat model:** what privilege the code runs at, sandboxing, what the attacker can already do before triggering.
- Bug class (class-specific verification requirements apply — memory corruption, logic, race/TOCTOU, integer, crypto, injection, info disclosure, DoS, deserialization each have their own decisive checks).
- Execution context: when/how this path is reached in normal execution; caller analysis (what constraints callers impose); architectural context (other protection layers); historical context (recent changes, known issues, prior reviews of this area).

## Route — standard vs deep

**Standard** when ALL hold: clear specific claim; single component; well-understood bug class; no concurrency/async in the trigger; straightforward source→sink flow. Work the linear checklist sequentially, documenting inline. Standard has two built-in escalation checkpoints that route to deep when complexity exceeds it.

**Deep** when ANY hold: ambiguous claim; cross-component path (3+ modules/services); race/TOCTOU/concurrency in the trigger; logic bug with no clear spec; standard verification inconclusive; explicitly requested. Track each phase as a task with dependencies.

Default: start standard.

## Batch triage (verifying several at once)

1. Run Step 0 for ALL bugs first — restatement collapses the obvious false positives immediately, cheaply.
2. Route each independently; process all standard-routed first, then deep.
3. After all verdicts, check for **exploit chains**: findings that individually failed may combine into a viable attack. (A chain that works is a new candidate and re-enters the gate as one item.)

## Output

Counts (X true positives, Y false positives), each TP with a brief description, each FP with its brief rejection reason — every verdict with documented evidence, never a bare label.

**Fleet mapping:** TRUE POSITIVE → the candidate proceeds to our candidate gate / judging (it is not yet `confirmed` — confirmation still requires the methodology's evidence bar, e.g. fork execution). FALSE POSITIVE → `rejected`, with the refuting evidence cited in the FINDINGS file. The devil's-advocate step is mandatory for anything that "looks clearly critical": argue the strongest case that it is NOT a bug, in writing, before the verdict.
