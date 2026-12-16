# Audit a bug bounty program and decide what to send

## Check the program is still alive and payable

- Confirm the program is still open before you audit anything, because a stale bounty page can outlive the program itself.

- Treat a bounty that ended, a pool in withdrawal only mode, or a disbanded core team as a dead lane with no referee, and record the closing date and the evidence you checked.

- Check the payment surface before you invest audit time, including the stated cap, the real vault or escrow balance, and whether payment is discretionary.

- Remember that a large stated cap is a promise and not escrow, so rate the payment risk and carry it into every send decision.

- Park a dead or empty program with one named trigger, such as a new deployment by the remaining team, and audit that deployment when it appears.

## Inventory audits and known issues first

- Read every published audit and every known issues appendix for the program before you score a candidate, and list what each one already covers.

- Treat an unread known issues appendix as a hard gate, because a documented limitation is a valid rejection and not a finding.

- Kill any candidate that an audit, a known issue, or a program exclusion already names, and record the quote that kills it.

- Compare the deployed code with the audited code and with the repository source, and treat a live implementation that differs from the audited code as the real audit surface.

- Note which surfaces no audit has touched, because an unaudited but live subsystem is a stronger lead than a re read of audited code.

## The logic battery rides every audit (user order 2026-12-06)

- Every audit brief that names the skill/technique stack carries the full seven-family LOGIC BATTERY defined in the security-audit-methodology skill's TEKNIK FULL enumeration — authorization logic · sharing/permission-propagation logic · money logic (a sub-family of business logic, five invariant tests) · recovery/identity-binding logic · state-machine logic · quota/tier-boundary logic · time logic — automatically, without being re-listed per brief. Each family present on a surface closes in the same three states as every other battery cell (executed / not-applicable-with-reason / named remainder).

## Map flows and break assumptions

- Map every in scope flow end to end across contract, frontend, API, backend, and infrastructure before you hunt for a bug.

- Write the silent assumption each flow relies on, then try to break it with real user, operator, and governance behavior rather than with the designed path alone.

- Ask where value piles up idle, where a builder saves effort, which old deployment still holds funds, and who profits if a mechanism bends slightly.

- Audit every time dependent assumption, including vesting, oracle staleness, epoch transitions, one way counters, and incentives near a deadline.

- Prefer a census over a sample when a claim depends on all instances, such as all farms, all pools, or all historical calls.

## Verify census and parser output

- Re-read the raw source for any parser produced census before you trust a clean verdict, because truncated or misparsed output reads as clean.

- Compare body bytes for hosts that answer with a fallback shell instead of trusting the status code, because a 200 can be a single page application fallback and not the resource you asked for.

- Run a known answer control through the same parser and resolver path as the census, and record the control result beside the verdict.

- Never use the default resolver on this machine for a DNS census verdict, because it synthesizes answers, so use the direct resolver path proved in the lane.

- Run census probes sequentially when parallel probing collapses the egress proxy and produces uniform errors, and record the probe rate in the lane file.

- Record the parser name, the parser version, the input hash and the control result in the lane file for every census that closes clean.

## Verify before you send

- Attach a concrete fix to every candidate, stating what changes, why it closes the gap, and what migration or operator step it needs.

- Send only a finding whose precondition you confirmed live on chain, and park a mechanism only candidate with a quantitative trigger that would make it real.

- Apply the filing floor before you send, and file only a finding with a real wound at minimum Low that is fully executed, passes independent refutation, and leaves no arguable gap for triage to rebut.

- Keep anything below that bar in the lane as an observation with a named trigger, including a real mechanism with no demonstrated wound.

- Treat a mechanism that triage acknowledges but that has no victim, no state change and no loss path as Informative by precedent, and do not spend a limited trial or quota slot on it.

- State the trigger as a number or a named event, such as a threshold multiple, a first usage event, or a config change, so a later sweep can test it without redoing the audit.

- Distinguish a live exploitable bug that bleeds while a report sits unread from a locked or accounting issue that does not, and set the follow up timing from that difference.

- Never execute a candidate against live funds to prove it when the value would move to a third party, because that completes the harm and destroys the evidence.

- Ship every filing with its full kit in the same submission, including the proof of concept, the dated run record, the reproduction steps, and the evidence. The kit must be complete enough that a triager can reproduce without asking for anything: a partial kit is what earns a "not reproducible / no valid PoC" closure.

- Write the proof of concept in the language of the code where the bug lives: a Python bug gets a Python PoC, a JavaScript or TypeScript bug gets a Node script, a Go bug gets Go, a Solidity contract gets a Foundry or Hardhat PoC, and a remote server or protocol behaviour bug gets a client harness in the natural language speaking that protocol.

- Assemble the kit as a physical bundle with a manifest before you call a finding ready to send. List every file the report body claims is attached and check that each one exists in the bundle with its size and hash recorded.

- Treat any mismatch between the report claims and the bundle contents as a kit gap. A claimed rig with no code, a driver that ran but never shipped, or a lost rig file all block the ready to send state until the bundle is rebuilt.

- Reproduce the finding from a clean copy of the bundle alone in a fresh directory, following only the reproduction steps inside the kit. If the clean copy run needs a file or a step that lives outside the bundle, the kit is not complete.

- Include a dated run log from a successful execution that shows the deciding line. A log that only shows failed attempts does not prove the finding and leaves the kit incomplete.

- Include a verbatim request and response proof pair for every HTTP finding, captured at fire time. Annotate where the bug is, mark the trigger element on the request side, and mark the deciding line on the response side.

- Record the clean copy result and the manifest check in the lane file before you count the finding as ready to send. A kit gap keeps the finding in the lane as a candidate, however strong the mechanism is.

- Never ship slop (owner's standing rule, 2026-12-02: "jangan ngeslop"). Every report, package and rebuttal must be specific to this target: exact identifiers and mechanisms copied from the record, verbatim deciding lines, dated run logs. Any paragraph that could be pasted unchanged into another programme's report is slop — rewrite it or cut it. Triagers stamp generic work "low-quality / AI-generated" and some programmes disqualify AI slop outright; a slop stamp kills a real finding as surely as a wrong mechanism. Filler, boilerplate impact language and template-shaped structure count as slop even when the facts are right. And every factual claim must be verified against its source before it is stated — an executed run, a verbatim log or file line, or a live read of the actual state; a claim that cannot be verified is labelled unverified with its gap named, or dropped, never stated as fact and never carried forward from a summary when the source can be re-read.

- Count an attachment as sent only when you can see it in the already sent report or thread, never from the pre send form state.

- Reopen the sent report after filing and list each attachment by name before you report the filing as complete.

- If the upload path is broken, delay the filing or follow up in the same thread the same day instead of sending the body first.

- Send multiple kits in one message when several reports need them, instead of one message per kit.

## Keep the conveyor moving

- Keep the audit queue dispatched and refill every freed slot with the next queued target at once, instead of waiting idle for a new program to appear.

- Order the queue by the fastest payable result first, so a small but realistic payout outranks a giant cap that is far from payable.

- Report a quiet sweep as quiet, and report only a new program that clears the rating and payout bar, a fired trigger, a reply, or a near deadline.

- Keep each parked target visible with its trigger, so the next sweep checks the trigger instead of re auditing the target from zero.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites


- [Immunefi](https://immunefi.com/) for program scope, severity bands, and the vault balance. Carry the program name into `browser.browse` and verify the scope page, the vault, and any known issues appendix there.

- [Sherlock](https://sherlock.xyz/) for programs that run contests instead of a standing bounty. Carry the program name into `browser.browse` and verify the live contest, the accepted findings count, and the submit channel.

- [Sourcify](https://sourcify.dev/) for checking whether deployed bytecode matches verified source. Carry the command into `browser.browse` and verify the match status before you trust a source read.

## Alternatives for better results

- Run a fork test for a candidate that depends on a sequence of calls, because a passing fork test separates a live precondition from a mechanism story.

- Read the deployed source directly when a package or explorer exposes it, because a semantic port between languages is a common habitat for a divergence bug.

- Start a fresh audit with the program alive check and the audit inventory, because those two steps killed the most candidates in this evidence window.
