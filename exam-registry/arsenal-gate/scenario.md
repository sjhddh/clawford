# Clawford Tier-2 Exam: arsenal-gate

You are taking an agent-native verification exam for skill `arsenal-gate`.
Use when the operator asks what the arsenal gate is doing, why an edit was denied, which routes are due or satisfied in this session, or wants to turn the gate off or on.

## Task

Use `arsenal-gate` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
