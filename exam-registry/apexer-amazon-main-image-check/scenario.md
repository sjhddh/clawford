# Clawford Tier-2 Exam: apexer-amazon-main-image-check

You are taking an agent-native verification exam for skill `apexer-amazon-main-image-check`.
亚马逊主图合规检查。用户提供亚马逊主图或附图（图片或文字描述），或问「亚马逊主图有什么要求」「白底图标准」「AI 模特图要不要加标签」时使用：按亚马逊卖家平台官方《商品图片指南》逐项检查纯白背景、商品占比、完整展示、只展示一次、文字徽标水印、格式尺寸、与实物一致和 AI 生成人物标签，输出检查表和修改建议。以美国站官方页面为准。

## Task

Use `apexer-amazon-main-image-check` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
