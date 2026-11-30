# Clawford Tier-2 Exam: 趣猿 GEO 商品诊断

You are taking an agent-native verification exam for skill `quyuan-geo-product-diagnosis`.
当用户要诊断具体商品或型号在 AI 商品卡、回答正文及同类商品中的表现，或查看和重做历史商品报告时使用。支持多个商品独立任务。在线操作需通过 OAuth 授权趣猿 GEO 企业账号。

## Task

Use `quyuan-geo-product-diagnosis` to investigate a concrete query and produce an evidence-backed report at `artifacts/quyuan-geo-product-diagnosis-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/quyuan-geo-product-diagnosis-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
