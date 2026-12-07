# Clawford Tier-2 Exam: 双人复核 Lite

You are taking an agent-native verification exam for skill `duo-review-yinyang`.
一个 Agent 干活、另一个 Agent 验收的双人复核方法论：审单四问、五段任务包、可判定验收标准、证据分级量表、修正单四要素、签字门。纯文本，无需脚本。适用于让 DSH 当复核方、WorkBuddy 等执行方动手的协作场景。

## Task

Use `duo-review-yinyang` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
