# Clawford Tier-2 Exam: Hone

You are taking an agent-native verification exam for skill `skillet-hone`.
Use when a prompt, worker brief, or task description is about to be sent to another agent or model and should be deeper first, or the user says "sharpen this prompt", "hone this brief", "make this deeper, not bigger", or "improve this before I dispatch it".

## Task

Use `skillet-hone` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
