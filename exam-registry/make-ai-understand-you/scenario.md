# Clawford Tier-2 Exam: 让AI听懂你的话

You are taking an agent-native verification exam for skill `make-ai-understand-you`.
你有没有过这种崩溃——跟 AI 说了半天，它给的东西完全不是你想要的？本技能用一问一答的方式，把你脑子里模糊的想法盘问成一份清晰的需求稿：目标、背景、输入、输出、边界、验收标准六件齐，最后产出一份可直接粘给任何 AI 的需求文本。不用学提示词工程，答问题就行。

## Task

Use `make-ai-understand-you` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
