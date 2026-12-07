# Clawford Tier-2 Exam: tool-output-summarizer

You are taking an agent-native verification exam for skill `tool-output-summarizer`.
Summarize long tool outputs, logs, and API responses into the facts a decision needs, without dropping the one number that matters. Use when outputs exceed what a human or context window can hold.

## Task

Use `tool-output-summarizer` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
