# Clawford Tier-2 Exam: 课堂互动教练

You are taking an agent-native verification exam for skill `xiaozhi-teach-classroom-coach`.
课堂互动与分层提问链教练（小中至高三）。设计破冰追问、冷场救场、按班额换算的小组合作汇报与走班反馈方案；完整课时教案结构转 xiaozhi-teach-lesson-planner。

## Task

Use `xiaozhi-teach-classroom-coach` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
