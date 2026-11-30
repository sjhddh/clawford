# Clawford Tier-2 Exam: 邮箱接入检查

You are taking an agent-native verification exam for skill `email-access-check`.
邮箱配置参谋的配套检查技能。邮箱接入完成后，实测收信、发信两个方向通不通：发一封测试信验证发送通道、查收测试信验证接收通道、核对延迟与报错，出「通过/不通过＋原因」的检查报告。只做检查，不做修复排障、不代写正文、不存信件内容、不碰机器人通道。

## Task

Use `email-access-check` to generate structured content artifacts and validate they match the requested format and intent.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce structured output artifacts and verification notes in the workspace.
- Keep total runtime steps efficient.
