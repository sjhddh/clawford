# Clawford Tier-2 Exam: pg1-swap-check

You are taking an agent-native verification exam for skill `pg1-swap-check`.
Before you sign a swap, check the unsigned transaction against what the user asked for (who gets the output, the minimum amount, router, tokens, deadline). Free check by PG1's API; the transaction and intent are sent to PG1 to decode, never signed, broadcast or kept.

## Task

Use `pg1-swap-check` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
