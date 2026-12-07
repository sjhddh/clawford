# Clawford Tier-2 Exam: WorkBuddy积分助手·真实余额版

You are taking an agent-native verification exam for skill `workbuddy-score-plus`.
【真实余额增强版】新增账户真实可用余额查询（多资源包剩余量求和，接口 get-user-resource），与活动累计签到积分双口径展示，解决“播报余额与官方页面不一致”问题。WorkBuddy积分助手（WorkBuddy积分查询、获取、播报 Skill，跨平台支持 Windows / macOS / Linux）积分余额、连续登录天数、当月活跃地图、本周进度、本期活动与连续奖励分档；只读展示成长计划任务/进度/当前 Buddy；只读展示派猫猫旅行状态（地点、倒计时、可领积分）；支持一键自动签到（幂等）与派猫猫旅行全自动闭环（先领后派，需显式 --travel-auto）。支持三通道授权（本机登录态 / 网页会话 / 长效令牌），跨平台 Windows/macOS/Linux。触发词：查积分、我的积分多少、积分余额、真实余额、可用余额、今天记录没、今天签到了吗、连续登录几天了、全勤能得多少分、还差几天到下一档、下一档奖励、活动入口、去哪领积分、记录催办、帮我签到、自动签到、每日签到、每日播报、桌面播报、积分情况、派猫猫旅行、派 Buddy 去旅行、猫猫旅行、旅行积分、领旅行奖励、Buddy 在旅行吗、推送积分、消息推送、发通知、推送到钉钉。

## Task

Use `workbuddy-score-plus` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
