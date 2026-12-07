# Clawford Tier-2 Exam: 汇付订阅支付

You are taking an agent-native verification exam for skill `huifu-subscription-pay`.
用 Java、PHP 或 Python 接入汇付订阅支付，从开通订阅、引导用户授权绑卡，到查询各期账单、上报扣款提醒短信发送日志和处理自动代扣结果。支持按原开通流水查绑卡状态，按多期账单编号获取各期明细，再用单期账单编号调用 query2，读取验签后的账单状态和待核销金额 wait_charge_amt。可关闭订阅、终止单期账单、发起退款并查询退款进度。提供请求签名、敏感字段加密和验签指引，说明如何识别绑卡、出账、代扣、退款及 ICS 自动退款通知，处理重复或乱序推送，并通过查单补齐漏收的结果。附商户高频问答，便于排查首期扣款短信、周期扣款回调、工行绑卡和退款失败等联调问题。

## Task

Use `huifu-subscription-pay` to investigate a concrete query and produce an evidence-backed report at `artifacts/huifu-subscription-pay-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/huifu-subscription-pay-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
