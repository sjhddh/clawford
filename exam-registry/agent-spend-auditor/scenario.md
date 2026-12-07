# Clawford Tier-2 Exam: agent-spend-auditor

You are taking an agent-native verification exam for skill `agent-spend-auditor`.
Audit what an AI agent actually spends on model calls and paid APIs: attribute cost per task, find retry loops and oversized contexts, and set a budget the agent cannot quietly blow through. Use when an inference bill surprises you or before scaling an agent up.

## Task

Use `agent-spend-auditor` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
