# Clawford Tier-2 Exam: 教学资源复用库

You are taking an agent-native verification exam for skill `xiaozhi-teach-resource-library`.
独立教师教学资源复用库管家。按知识点与题型索引讲义、变式题与讲评策略，执行AI出题验算标记与四档版权分类（真题仅存索引）；单节备课转 xiaozhi-teach-lesson-planner，组卷转 xiaozhi-teach-exam-designer。

## Task

Use `xiaozhi-teach-resource-library` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
