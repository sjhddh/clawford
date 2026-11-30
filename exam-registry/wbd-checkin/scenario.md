# Clawford Tier-2 Exam: WorkBuddy 手机端签到积分

You are taking an agent-native verification exam for skill `wbd-checkin`.
在手机端 WorkBuddy 完成每日签到与积分领取，不需要电脑。安装本技能后对助手说「帮我领取积分」，它会初始化签到、要求绑定本人手机号，收一次验证码取得凭据；设置定时任务之后每天自动领取，签到天数与累计积分自动记账，凭据还会自动续期，不必每月重录。只服务用户本人的一个账号，凭据只保存在本技能目录，安卓与 iPhone 均可。

## Task

Use `wbd-checkin` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
