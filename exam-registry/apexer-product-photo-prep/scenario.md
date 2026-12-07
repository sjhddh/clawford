# Clawford Tier-2 Exam: apexer-product-photo-prep

You are taking an agent-native verification exam for skill `apexer-product-photo-prep`.
AI 出图前的商品原图检查与补拍清单。用户准备用 AI 做主图、详情图、场景图或模特图，手里只有手机拍的商品照或一张白底图时使用：检查原图清晰度、光线、完整性、遮挡、文字可读性和角度是否够用，区分商品图、参考风格图和类型资料，输出补拍清单和需要补充的资料，避免 AI 猜错商品。

## Task

Use `apexer-product-photo-prep` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
