# Clawford Tier-2 Exam: 小说去AI味

You are taking an agent-native verification exam for skill `novel-humanize`.
把 AI 味十足的小说稿子改写得像真人作者写的——去模板句、去解说腔，补具体细节、人情世故和对白潜台词；按体裁（网文/言情/悬疑/文学）调整标准，改前备份、改后保真校验，可选记录 AI 检测结果做改前改后对比。用户说「去AI味」「降AI率」「AI味太重」「太像AI写的」「加点人味」「写得像人写的」「过AI检测」「AIGC率太高」「这段小说润色得不像AI」时使用；全程本地运行、不依赖任何 API key；只处理小说、网文、短篇故事等叙事性文字，不用于论文、公文、营销文案。

## Task

Use `novel-humanize` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
