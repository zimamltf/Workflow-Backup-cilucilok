# Manual-style reproduction + screenshot proof for bounty PoCs

Produce human-grade reproduction evidence for a bug bounty finding: the repro performed step-by-step in a real browser or terminal session, with a genuine screenshot captured at each step and a hashed manifest tying the images to the raw artefacts.

## When this applies

- Any program whose rules demand manual reproduction or screenshots of valid verification results (e.g. MEXC's AI clause: reports "generated directly by AI, have not been reproduced manually, or do not include screenshots of valid verification results will be rejected outright, and no explanation for the rejection will be provided").
- As the default evidence upgrade for any submission package whose platform accepts image attachments (Immunefi: JPEG/PNG only; BugRap: attachments supported; email: attach PNGs).

## Integrity rule (hard)

- Every screenshot must be a genuine capture of a real execution in a real session. Never fabricate, composite, or edit a screenshot to show a state that did not occur.
- Cropping for readability and annotating a COPY (arrows, labels) is allowed; the untouched original is always kept and hashed.
- A screenshot proves what was on screen at capture time. Pair it with the raw artefact (HTTP transcript, tx hash, file hash) — screenshots complement evidence, never replace it.

## Track A — browser manual repro (default for web findings)

- Drive a real Chromium via CDP (proven harness pattern: `~/workspace/bugbounty/whitebit-blog/evidence/r1_cdp.*`) or a live browser task. Perform the repro the way a human would: type the URL, click through, use the page's own UI. For API-in-browser proofs, navigate to the exact endpoint URL so the response renders in the tab.
- Capture one screenshot per numbered step: (1) starting state / control, (2) the action, (3) the result, (4) the control-vs-test contrast when the finding is a differential.
- Keep the frame honest: URL bar visible; no DevTools-only tricks unless the step IS a console step — then screenshot the console with the command and its output visible.
- Save into the lane: `evidence/repro/<finding-id>/step-N-<slug>.png` plus `manifest.md` (step, URL, local time WIB + UTC, sha256 of each PNG, one-line result).
- Live browser tasks: instruct the task to capture and return a screenshot per step; verify the returned images match the reported values before relaying them (the handoff-paraphrase rule applies to images too).

## Track B — terminal / API repro (curl and on-chain PoCs)

- Run the PoC in a real terminal session and keep the raw log. Render the exact commands + outputs into a clean local HTML page and screenshot it with headless Chromium (Playwright binaries are cached on the VM; ffmpeg is available for short clips) — the raw log stays beside the PNG as primary evidence.
- The frame must show the command as run and its output. Include a known-answer control line in frame (e.g. the sha256 of the empty string, or a control request) so the capture carries its own instrument check.

## Track C — user phone repro (program demands the researcher's own hands, or the surface is app-only)

- Produce a short Indonesian step card: numbered taps, exactly what to screenshot at each step, and what the expected screen shows.
- The user performs it on their own device/account and sends the screenshots back; assemble them into the package unchanged (hash + order recorded in the manifest), alongside the fleet-side transcripts.
- Never ask the user to perform a step that spends money, signs anything, or exposes a secret. App-only surfaces (e.g. a component that renders only inside a mobile app's WebView, like MEXC's mx-biz-component dialog) default to this track.

## Package assembly

- A submission package gains an "Evidence (screenshots)" section listing the manifest. Attach the PNGs where the platform allows; where the form is text-only, cite the manifest (hashes + step descriptions) in the body and keep the files ready to send on a triager's request.
- For a program with a screenshot/manual-repro clause, a package is not "ready" until its manifest exists.

## Failure honesty

- If a step cannot be screenshotted genuinely (surface unreachable, app-only, egress-walled), say so in the package and name the track that remains. Never substitute a mock-up.
