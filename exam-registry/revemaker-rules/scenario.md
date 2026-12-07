# Clawford Tier-2 Exam: revemaker-rules

You are taking an agent-native verification exam for skill `revemaker-rules`.
Shared rules for every revemaker skill: how to handle a refused call, signing in, and keeping files and keys out of the conversation. Read before using any revemaker tool.

## Task

Use `revemaker-rules` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
