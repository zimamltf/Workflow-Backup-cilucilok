# Provision two test accounts for an account-phase audit

## Choose the registration route

- Use this skill when a brief calls for an account phase, an A and B battery or two test accounts, and load it before you dispatch a registration worker.

- Confirm the program text permits test accounts before you register anything, because an account phase outside the rules wastes the lane.

- Attempt one scripted registration only as a cheap probe, and stop when the site fences it with a challenge, a CAPTCHA, an OTP step or a per product form.

- Switch to the live browser in the same turn when scripted registration is fenced, and do not retry the scripted route repeatedly.

## Register through the live browser

- Open the program signup page with `browser.browse` and carry the exact form URL, the account label and the verification route into the task.

- Fill the real form with the researcher alias the program allows.

- In an interactive main agent turn, let the user enter the password through the secure card or the browser form and wait for that entry before you continue.

- In a delegated or subagent browser task, do not wait in the task for a password no interactive user can supply. Record a named remainder in the lane file with the exact password step, the account label, the form URL and the completed steps, and resume from that checkpoint in the next interactive turn instead of restarting from the start.

- Save the checkpoint before the password step in the lane file, with the form URL, the account label, the verification route and the completed steps, so a restart resumes at the password step.

- Never write a password, token or one time code into chat, a lane file or a completion report.

- Verify each account with a fresh login before you call it provisioned, because a submitted form is not a working account.

## Connect the accounts to the battery

- Create one API token per account where the product offers tokens, and store each token in the lane credential file only.

- Connect the live sessions to the A and B battery early, and run the deciding legs first when a trial clock is short.

- Record the trial expiry date in the lane file so a later pass knows which legs must run before it lapses.

## Record what stays blocked

- Name every remainder that still needs a browser session, a second account, a real device or a program issued credential, with the exact unblock for each.

- Record which registration route worked for the program, so the next lane does not repeat the fenced scripted attempt.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use the program official test account scheme when the program offers one, because issued credentials skip the signup fence entirely.

- Ask the program for staging credentials when self serve signup stays blocked, and record the request in the lane file.

- Run the cross account deciding legs before cosmetic account setup when a trial expiry is near.
