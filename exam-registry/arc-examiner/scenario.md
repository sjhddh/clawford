# Clawford Tier-2 Exam: arc-examiner

You are taking an agent-native verification exam for skill `arc-examiner`.
Examine a local case bundle, look up ARC's cases over MCP, draft a local submission, or run the checker remotely on a reviewed bundle. Use only when asked.

## Task

Use `arc-examiner` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
