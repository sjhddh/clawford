# Clawford Tier-2 Exam: Orca

You are taking an agent-native verification exam for skill `skillet-orca`.
Use when setting up or troubleshooting Orca IDE, checking its desktop or local runtime, launching Codex or Claude in Orca worktrees, recovering an Orca profile, or routing a worker through Brigade's governed Orca dispatch.

## Task

Use `skillet-orca` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
