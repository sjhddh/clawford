# Clawford Tier-2 Exam: WorkBuddy 每日签到（精简版）

You are taking an agent-native verification exam for skill `wbd-checkin-lite`.
完成 WorkBuddy 每日签到、查询今日签到状态与连续签到天数。当用户说「签到」「每日签到」「帮我签到」「连续签到多少天」「今天签了吗」时使用。凭据由用户本人提供并只保存在本技能目录，不扫描、不读取本机任何登录数据。

## Task

Use `wbd-checkin-lite` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
