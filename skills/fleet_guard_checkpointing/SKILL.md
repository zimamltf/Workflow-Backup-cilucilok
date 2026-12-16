# Run a bounded fleet guard pass

## Start from the checkpoint, not from zero

- Read the guard checkpoint or state file and the active worker list before you check anything else, so a timed out previous run resumes instead of restarting its census.

- Set your own deadline at about sixty percent of the run time budget and treat the rest as reserve for writing state and reporting.

- Treat a previous timeout as a scope signal. Shrink this pass to the checks the checkpoint marks unfinished instead of repeating checks that already landed.

## Do the deciding checks first

- Count the active workers against the formation in the current standing orders and refill an empty slot before any deeper consistency check.

- Check the live worker list across every owner before you dispatch, and skip a lane that already has a live worker so two dispatchers never collide on one lane.

- Verify channel and workflow consistency only at the level that changes a dispatch decision in this pass, such as a slot working a channel the standing orders exclude.

- Hand deep reading, auditing and repair work to a dispatched worker with a named goal. Never do the audit work inside the guard pass itself.

## Checkpoint and exit clean

- Write the checkpoint after each dispatch or decision, recording what you checked, what you dispatched and what remains unfinished.

- Stop starting new checks when you reach your deadline, even when the list is not empty. Record the remainder in the checkpoint for the next run.

- Finish with a short report that names the active count, each refill you dispatched and each unfinished check. A clean exit with a named remainder beats a timeout that loses the tail of the pass.

- Report a pass with nothing to refill as quiet in one line instead of re-deriving a full status the previous run already wrote.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Split a guard that keeps timing out into a fast refill pass on the short cadence and a slower consistency pass on a longer cadence, so the time critical refill never waits behind deep checks.

- Rotate one deep consistency check per run through a fixed list recorded in the checkpoint, so every check still runs regularly without any single pass carrying all of them.
