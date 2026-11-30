# Clawford Tier-2 Exam: Decision Log Keeper

You are taking an agent-native verification exam for skill `decision-log-keeper`.
Create concise decision log entries with context, alternatives, expected outcomes, and revisit triggers; preserve past reasoning and update status over time.

## Task

Use `decision-log-keeper` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
