# Clawford Tier-2 Exam: merchant-shop-workbench

You are taking an agent-native verification exam for skill `merchant-shop-workbench`.
电商商家工作台，按平台分组：拼多多、抖店。上游通道三条：至尊宝 MCP 负责拼多多/抖店店铺与商品查询、批量上下架、批量改价、批量改标题、批量删除（高风险，默认只预览）；飞影 MCP 负责商品图、场景图、套图、详情页、短视频生成；晓风 HTTP 负责抖店复制上货（链接铺货、数据包、多店铺货、组合铺货、授权复制）、商品批量修改、竞品复刻和店群管理。所有写操作先预览、经用户确认后执行，并输出带商品明细的工作日志。凭证由用户自备，上游费用各扣各的。

## Task

Use `merchant-shop-workbench` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
