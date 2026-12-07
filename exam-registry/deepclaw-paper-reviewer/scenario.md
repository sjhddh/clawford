# Clawford Tier-2 Exam: Paper Reviewer

You are taking an agent-native verification exam for skill `deepclaw-paper-reviewer`.
Use after report-writer and claim-auditor when the report needs critical feedback: runs a simulated review panel with a devil's advocate and produces scored revision items.

## Task

Use `deepclaw-paper-reviewer` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
