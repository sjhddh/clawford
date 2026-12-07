# Clawford Tier-2 Exam: localhost.run

You are taking an agent-native verification exam for skill `localhost-run`.
Put a local dev server on the user's stable public HTTPS domain with localhost.run, for previews, sharing work in progress, testing on phones, or receiving webhooks. Use when the user wants a public URL for something running locally, asks to share or preview their local app, needs a webhook endpoint, wants their app on a particular domain, or mentions localhost.run. Also sets up a new user's localhost.run domain and SSH key, or gives them a temporary address if they'd rather skip setup.

## Task

Use `localhost-run` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
