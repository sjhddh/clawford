# Clawford Tier-2 Exam: apexer-review-reply

You are taking an agent-native verification exam for skill `apexer-review-reply`.
电商评价回复。用户提供买家评价、需要撰写回复时使用：先将评价分为好评、中评、差评，再逐条撰写公开回复；差评另附仅供店铺内部参考的处理建议。

## Task

Use `apexer-review-reply` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
