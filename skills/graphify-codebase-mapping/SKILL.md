# Graphify codebase mapping (audit aid)

Installed 2026-11-15 from the user's X-post find (Graphify-Labs/graphify, Apache-2.0, v0.9.108), vetted by reading the repo + pyproject (tree-sitter based, code parsing fully local, no postinstall scripts). Binary: `~/workspace/tools/graphify-venv/bin/graphify` (isolated venv — do NOT pip-install globally).

## When to use
Before/during a deep-scan of a LARGE target codebase (rule of thumb >20k SLOC, e.g. Spark ~471k LoC, SYMMIO ~28.7k SLOC) to build the flow/coverage map faster: which modules call what, where the value-moving paths cluster, which surfaces exist. It complements — never replaces — the coverage ledger in the security-audit-methodology skill.

## How
- Run it on a COPY of the target source under the target's `~/workspace/bugbounty/<slug>/` workdir, never inside a directory with credentials or unrelated user files: `~/workspace/tools/graphify-venv/bin/graphify .` (or the `/graphify` flow it registers — we use the CLI directly).
- Outputs land in `graphify-out/` (`graph.json`, `GRAPH_REPORT.md`, `graph.html`). Query the JSON/report for call paths and communities instead of grepping blind.
- CODE-ONLY mode: code parsing is local tree-sitter AST (deterministic, nothing leaves the machine). Do NOT enable any cloud sync, account, or API-key semantic pass over a target's docs/PDFs — target material stays on our machines.

## Cautions (hard rules)
- The graph is a NAVIGATION AID, not evidence. Edges tagged INFERRED are guesses; every candidate still needs the source read + candidate gate + PoC per the audit methodology. A path shown in the graph proves nothing by itself.
- GRAPH_REPORT "suggested questions" are leads for the coverage ledger, not findings.
- Version moves fast (0.9.x); re-check `graphify --version` and re-vet on upgrade before relying on new behaviour.
