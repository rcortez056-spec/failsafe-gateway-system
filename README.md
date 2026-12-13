# Fail-Safe Gateway System (Demo)

A simulated routing gate for agent workflows. It validates an incoming payload, passes clean payloads forward, and flags failed payloads for human review.

## Live Demo

https://ramon-fail-safe-v2.netlify.app: browser demo with scripted scenarios. It makes no live API calls.

## What the Demo Does
- Validates form input before routing. The checks (email contains `@`, company and job title not empty) really run in the browser. **Clean payload** uses what you type, or sample values if the fields are empty. The other buttons send fixed payloads.
- Path A: passes clean payloads forward.
- Path B: when validation fails or the enrichment API times out (the timeout is scripted, there is no API), sets Status = Requires_Human_Review, logs the reason, and adds the item to an alert list.

## Honest limits
- Everything runs in one browser tab. The "database" and the human review queue are on-screen lists that reset when you reload.
- There is no server, no stored log and no real enrichment call.
- The repo has no tests or CI because it contains no logic outside one HTML page.

## Planned (Not Yet Built)
- Credential and secret scanning
- Prompt-injection detection
- Quarantine queue
- Live enrichment API calls
- Persistent audit log and monitoring dashboard

## Stack
- Hosting: Netlify
