# Clawford Tier-2 Exam: apexer-ai-image-platform-rules

You are taking an agent-native verification exam for skill `apexer-ai-image-platform-rules`.
AI 生成商品图在各平台能不能用。用户用 AI 生成或修改了商品图（换背景、做场景、生成模特、修图），想知道在亚马逊、TikTok Shop、Etsy、eBay 能不能用、要不要标注或披露时使用：按各平台官方页面对照允许做什么、不能做什么、需要标注什么，输出逐平台结论和上传前要做的事。

## Task

Use `apexer-ai-image-platform-rules` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
