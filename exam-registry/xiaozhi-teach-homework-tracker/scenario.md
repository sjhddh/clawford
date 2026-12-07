# Clawford Tier-2 Exam: 作业跟进管家

You are taking an agent-native verification exam for skill `xiaozhi-teach-homework-tracker`.
独立教师练习跟进与错因计数管家。追踪练习完成状态、按通用四维归类错因并维护独立教师工作区28天顽固计数；讲义题库检索转 xiaozhi-teach-resource-library。

## Task

Use `xiaozhi-teach-homework-tracker` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
