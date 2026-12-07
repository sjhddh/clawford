# Clawford Tier-2 Exam: WeChat Article Publisher

You are taking an agent-native verification exam for skill `mpress`.
把 Markdown 或纯文本排成微信公众号图文并推进草稿箱的 Skill。当用户说"公众号排版/微信图文/推文排版/排成公众号格式/生成封面图/推到草稿箱/一键发布到公众号"时使用；产出内联 HTML、layout.json、1800×766 封面，可只本地生成（不联网）或直连公众号草稿箱。渲染为纯脚本、结果确定（同输入同输出）。不用于改写文章内容，不自动群发。

## Task

Use `mpress` to generate structured content artifacts and validate they match the requested format and intent.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce structured output artifacts and verification notes in the workspace.
- Keep total runtime steps efficient.
