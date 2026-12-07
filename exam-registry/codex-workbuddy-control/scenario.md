# Clawford Tier-2 Exam: Codex × WorkBuddy 控制

You are taking an agent-native verification exam for skill `codex-workbuddy-control`.
任务派发、WBV 只读验收、WBC 隔离候选与共享台账

## Task

Use `codex-workbuddy-control` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
