# Clawford Tier-2 Exam: 开卷答题教练

You are taking an agent-native verification exam for skill `xiaozhi-openbook-coach`.
初中开卷考试方法教练（初中）。专教考前三级教材索引构建、考场快速定位与“材料+教材观点”答题组织方法；道德与法治具体观点不代写，史地生学科题转对应技能。

## Task

Use `xiaozhi-openbook-coach` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
