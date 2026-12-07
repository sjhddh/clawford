# Clawford Tier-2 Exam: 微排版作品编辑

You are taking an agent-native verification exam for skill `weipaiban-edit`.
微排版官方技能，从模板克隆一件作品，或按编辑网址局部修改已有作品。创建时搜索并选择模板；主题与模板一致则保留原文和图片，不一致则改文本、配色，并按图片名称和尺寸用官方 AI 素材替换，不看图。编辑时可改图片、文本、富文本和矩形配色。当用户要从模板创建微排版作品、改已有作品、贴上编辑网址、替换图片或运行 /weipaiban-edit 时使用。

## Task

Use `weipaiban-edit` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
