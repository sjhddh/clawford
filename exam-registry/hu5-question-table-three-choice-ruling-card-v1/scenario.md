# Clawford Tier-2 Exam: 问题表三选一裁定卡

You are taking an agent-native verification exam for skill `hu5-question-table-three-choice-ruling-card-v1`.
当用户列出多项待决事项、需逐项三选一（要／不要／待办）拍板时，用平台原生选卡回收结构化勾选、分流执行并归集待办。 触发词：问题表、逐项拍板、三选一裁定、勾选结果、待办备忘录、让我选/勾选、以后按这个格式回复。 单项确认、纯问答不触发。出件以结构化结果模板落痕，默认不擅办：未逐项表态的既不执行也不默认挂起。

## Task

Use `hu5-question-table-three-choice-ruling-card-v1` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
