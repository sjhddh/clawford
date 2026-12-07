# Clawford Tier-2 Exam: 排课与课时管理

You are taking an agent-native verification exam for skill `xiaozhi-teach-schedule-manager`.
独立教师合规排课、调补课与课时包登记管家。检测时段冲突、登记新购课时包与补课候选（严守校外培训时段与收费跨度规范）；上完单节课扣课时与课后记录转 xiaozhi-teach-lesson-log。

## Task

Use `xiaozhi-teach-schedule-manager` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
