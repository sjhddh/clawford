# Clawford Tier-2 Exam: tasks

You are taking an agent-native verification exam for skill `tasks`.
Equivalent of /speckit.tasks in the smard-agent-flow-git method. Assembles the SPECS-TASKS-BRIDGE - coverage map from the ratified requirement to the executor's canonical specs and tasks, discovered commitments and a bounded autonomy mandate. Use when specifying or delegating execution.

## Task

Use `tasks` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
