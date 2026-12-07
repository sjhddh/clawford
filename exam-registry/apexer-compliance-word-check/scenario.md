# Clawford Tier-2 Exam: apexer-compliance-word-check

You are taking an agent-native verification exam for skill `apexer-compliance-word-check`.
电商文案合规词自查。用户提供标题、卖点、详情页、海报或图上文字，需要检查极限词、功效承诺、虚假宣传风险时使用：输出风险词、原因、替换建议和修改后的全文。仅供自查，不是法律意见，以平台规则为准。

## Task

Use `apexer-compliance-word-check` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
