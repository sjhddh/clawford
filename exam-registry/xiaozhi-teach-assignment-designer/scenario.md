# Clawford Tier-2 Exam: 作业设计师

You are taking an agent-native verification exam for skill `xiaozhi-teach-assignment-designer`.
分层作业与批改量规设计师（小中至高三）。严守各学段作业时长红线，设计基础/巩固/拓展任务卡与预计用时；整卷双向细目表命题转 xiaozhi-teach-exam-designer。

## Task

Use `xiaozhi-teach-assignment-designer` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
