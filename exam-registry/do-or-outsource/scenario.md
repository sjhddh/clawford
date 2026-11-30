# Clawford Tier-2 Exam: 该自己干还是外包？30秒分诊

You are taking an agent-native verification exam for skill `do-or-outsource`.
一件事纠结该自己做还是交出去？过一遍四问：耗时、专业度、重复度、心态成本——30 秒给出三选一结论：自干、外包、还是做成工具。结论带理由和外包验收标准，不和稀泥。来自一人公司参谋实战。

## Task

Use `do-or-outsource` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
