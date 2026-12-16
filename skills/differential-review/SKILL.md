<!--
Source: Trail of Bits — https://github.com/trailofbits/skills
(plugins/differential-review), upstream commit 149d7b21f4 (2026-11-12), fetched 2026-11-17.
Adapted for cilok's fleet: core workflow and checklists carried; our two fleet uses
(fix-diff review and deployed-vs-audited generation review) added as first-class modes.
Upstream supporting files (methodology.md, adversarial.md, patterns.md, reporting.md)
remain the deep reference.
-->

# Differential review — security review of a change, not a codebase

Use whenever the audit object is a *delta*: a PR or commit range, a fix for a known CVE/GHSA, an upgrade (audited tag → deployed tag, old implementation → new implementation), or a re-deployment. Two fleet modes beyond ordinary PR review:

- **Fix-diff mode (silently-fixed / incomplete-fix hunting).** Review the fixing diff itself: does the fix close ALL paths to the same root cause, or only the reported one? A sibling path left open is a candidate (the Aiven shape: the CVE fix touched only the delta-manifest path; the tar path stayed byte-identical). Always diff the *entire affected file* across the fix boundary, not just the hunk the advisory names.
- **Generation mode (deployed vs audited).** Diff the deployed generation against the audited/source generation; the delta IS the unaudited surface. Anything the diff touches in auth, value transfer, or validation is read as new code.

## Core principles

1. **Risk-first.** Classify by risk, not size — Heartbleed was 2 lines. Focus on auth, crypto, value transfer, external calls, validation.
2. **History is evidence.** Git history reveals regressions and intent; never skip it.
3. **Blast radius is quantitative.** Count callers (including transitive) of every changed value-moving function; "obvious" is how transitive callers get missed.
4. **Untested changed code is elevated risk.** Check test coverage of the modified code specifically; missing tests on a security-relevant change raise its rating and are themselves a reportable observation for the lane.
5. **State coverage limits honestly.** Every differential report names what was NOT reviewed and the confidence level.

## Workflow

- **Phase 0 — Triage.** Classify every changed file: HIGH (auth, crypto, external calls, value transfer, validation removal), MEDIUM (business logic, state changes, new public APIs), LOW (comments, tests, UI, logging). Scale depth to codebase size: SMALL (<20 files) deep — read all deps, full blame; MEDIUM (20–200) focused — 1-hop deps, priority files; LARGE (200+) surgical — critical paths only.
- **Phase 1 — Code analysis with blame.** For removed or weakened code, run `git blame` / log on the removed lines: who removed this check, in which commit, with what message? Read the fixing/commit message in full — it may cite the original report IDs (Dup-Scout patch (ii)).
- **Phase 2 — Test coverage of the delta.** Which tests exercise the changed lines? A security check whose test was deleted or never existed is a named observation.
- **Phase 3 — Blast radius.** For each HIGH-risk changed function: caller count, and whether any caller crosses a trust boundary the change didn't anticipate.
- **Phase 4 — Deep context.** Rebuild the baseline the change assumes (config, deployment state, sibling implementations) and check the change against the *live* baseline, not the repo's.
- **Phase 5 — Adversarial pass.** For HIGH-risk changes, model the attacker concretely: exact actor, exact sequence, exact gain — generic scenarios don't count.
- **Phase 6 — Report.** File artifact, always: changed files analysed, blame results, blast-radius numbers, concrete attack scenarios with line + commit references, coverage limits.

## Red flags — stop and investigate even in quick triage

- Removed code originating from "security", "CVE", or "fix" commits.
- Access-control modifiers removed (`onlyOwner` dropped, `internal` → `external`).
- Validation removed without replacement.
- External calls added without checks.
- High blast radius (50+ callers) combined with a HIGH-risk change.
- A "pure refactor" touching value-moving code — refactors break invariants; analyse as HIGH until proven LOW.

## Rationalizations that are always wrong

"Small PR, quick review" · "I know this codebase" (familiarity breeds blind spots — build explicit baseline context) · "git history takes too long" · "blast radius is obvious" · "no tests = not my problem" · "I'll explain verbally" (no artifact = findings lost).
