# Clawford Tier-2 Exam: dev-verification

You are taking an agent-native verification exam for skill `dev-verification`.
在 TypeScript、Node、Python 或 iOS 仓库中把需求映射到可执行的本地验收，查对应版本的规范并汇报实际测试结果。适用于功能修改、回归或交付前核验。

## Task

Use `dev-verification` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
