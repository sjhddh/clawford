# Clawford Tier-2 Exam: 汇付支付集成

You are taking an agent-native verification exam for skill `huifu-pay-integration`.
汇付支付/斗拱支付交易接入与排障。用于聚合支付、托管支付、余额支付、延时交易、checkout-js及微信/支付宝/银联/抖音渠道；覆盖下单、查单、关单、退款、分账、对账、账户余额/流水/汇总，以及主动取现、资金代发、出金/批量出金/结算记录和DM额度查询。支持Java/PHP/Python官方SDK、完整DTO、签名验签、敏感字段加密、通知、幂等、终态与查单补偿。商户进件、开户、子账户/结算配置和业务开通使用huifu-merchant-onboarding；任务跨开户配置与支付出金时联用两个skill。

## Task

Use `huifu-pay-integration` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
