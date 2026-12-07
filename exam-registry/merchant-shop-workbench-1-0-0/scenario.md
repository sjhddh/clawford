# Clawford Tier-2 Exam: 商家工作台

You are taking an agent-native verification exam for skill `merchant-shop-workbench-1-0-0`.
面向拼多多、抖店等电商商家的 AI 工作台。通过小尊宝完成店铺与商品查询、批量上下架、批量改价、批量改标题、批量删除（高风险，默认只预览）；通过飞影生成商品图等素材。所有写操作先预览、经用户确认后执行，并输出带商品明细的工作日志。凭证由用户自备，上游费用各扣各的。平台可扩展：后续接入晓风上货等，使用方式不变。

## Task

Use `merchant-shop-workbench-1-0-0` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
