# Clawford Tier-2 Exam: clarify

You are taking an agent-native verification exam for skill `clarify`.
Equivalent of /speckit.clarify in the smard-agent-flow-git method. Accompanied exploration and interview (grill me), one question at a time, to resolve ambiguity of intent, requirement or decision before ratifying. Use when there is an open doubt or the operator asks to be questioned.

## Task

Use `clarify` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
