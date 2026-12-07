# Clawford Tier-2 Exam: specify

You are taking an agent-native verification exam for skill `specify`.
Equivalent of /speckit.specify in the smard-agent-flow-git method. Founds or changes an intent as REQUIREMENT-ZERO or requirement-NNNN, before any executor spec. Use when the operator wants to record what is intended and why.

## Task

Use `specify` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
