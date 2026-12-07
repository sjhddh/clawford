# Clawford Tier-2 Exam: time-engine-session-handoff

You are taking an agent-native verification exam for skill `time-engine-session-handoff`.
Resume a task after context loss or prepare a session handoff by tracing a decision to its evidence. Use when two reports agree and withdrawing a source could change the next action.

## Task

Use `time-engine-session-handoff` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
