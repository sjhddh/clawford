# Clawford Tier-2 Exam: credentials

You are taking an agent-native verification exam for skill `credentials`.
Secure credential handoff for any MCP-server task. Use automatically when a task prompt mentions login, credentials, password, sign in, log in, auth, or token (e.g. "login to instagram with credentials then scrape posts"). The rule: secrets NEVER pass through the model — have the user type them into a terminal or headed browser, set env vars, or store them in the local vault; reference them without ever seeing, printing, or logging the values.

## Task

Use `credentials` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
