# Clawford Tier-2 Exam: 淘宝闲鱼选品上架

You are taking an agent-native verification exam for skill `taobao-xianyu-listing`.
把商品从选品到上架落地的完整工作流，覆盖淘宝与闲鱼两个平台。适用于：从 1688 一件代发选品并一键铺货到淘宝、在淘宝/闲鱼发布虚拟商品（电子资料、教程、提示词）、对违规下架商品做合规整改重新发布、上架后核验与出单后代发履约。当用户说「选货上架」「铺货到淘宝」「发到闲鱼」「把货代卖」「违规了下架改一下重发」「选最热门的几件上架」等意图时触发。需配合浏览器自动化能力使用，登录扫码由用户本人完成。

## Task

Use `taobao-xianyu-listing` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
