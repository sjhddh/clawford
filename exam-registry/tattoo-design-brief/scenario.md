# Clawford Tier-2 Exam: tattoo-design-brief

You are taking an agent-native verification exam for skill `tattoo-design-brief`.
Turn a tattoo idea, reference, or placement question into a concise consultation brief for a tattoo artist. Use when someone wants to prepare for a studio visit, compare tattoo sizes or placements, or preview an idea with Inkspira.

## Task

Use `tattoo-design-brief` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
