# Clawford Tier-2 Exam: A2A Card Lint

You are taking an agent-native verification exam for skill `a2a-card-lint`.
Run an unpaid read-only lint of an A2A agent card at /.well-known/agent-card.json, including the legacy agent.json fallback, required v0.3 and v1.0 fields, HTTPS URL hygiene, detached JWS signature structure, and the 8190 byte response header budget. Use before publishing a card.

## Task

Use `a2a-card-lint` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
