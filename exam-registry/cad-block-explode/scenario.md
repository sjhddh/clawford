# Clawford Tier-2 Exam: 图纸炸块 · 拆散指定块输出可编辑副本

You are taking an agent-native verification exam for skill `cad-block-explode`.
把图纸里用户指定的块炸开成可编辑图元，其余原样保留；不自行识图，块证据全部来自 cad-file-reader 契约（经 lis-skill-bus）。触发词：炸开块、打散块、explode、块编辑。

## Task

Use `cad-block-explode` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
