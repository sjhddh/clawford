# Clawford Tier-2 Exam: 中文公文写作

You are taking an agent-native verification exam for skill `chinese-official-writing`.
用于中文公文、工作材料和新闻稿件的起草、改写、压缩、降 AI 味、审校把关及国标 Word 排版，覆盖请示、报告、通知、函、纪要、方案、总结、讲话与新闻评论等。

## Task

Use `chinese-official-writing` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
