# Clawford Tier-2 Exam: 发信回执核对

You are taking an agent-native verification exam for skill `email-receipt-verify`.
邮箱配置参谋的配套核对技能。信发出去之后，核对回执与送达状态：验回执字段、查已发送记录、识别退信警告，出三级结论的核对报告。只做核对，不做发送动作、不做接入排障、不代写正文、不臆造送达成功。

## Task

Use `email-receipt-verify` to generate structured content artifacts and validate they match the requested format and intent.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce structured output artifacts and verification notes in the workspace.
- Keep total runtime steps efficient.
