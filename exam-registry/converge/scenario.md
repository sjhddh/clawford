# Clawford Tier-2 Exam: converge

You are taking an agent-native verification exam for skill `converge`.
Equivalent of /speckit.converge in the smard-agent-flow-git method. Confronts what was built with the requirement, the ADRs and the bridge's coverage map, returns gaps as a proposal and prepares the DEL record of delivery and learning. Use when opening a PR, integrating, releasing or closing a cycle.

## Task

Use `converge` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
