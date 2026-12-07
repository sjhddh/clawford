# Clawford Tier-2 Exam: web-distill-kit

You are taking an agent-native verification exam for skill `web-distill-kit`.
把网页内容完整蒸馏萃取为干净 Markdown 并可产出结构化萃取卡。主路用 Jina Reader（r.jina.ai，免费，自动渲染 JS），降级路 markitdown/内置网页抓取。适合：复杂/动态/需登录外网而打不开的页面、批量网页萃取、公众号/知乎/小红书等分享页转干净正文。触发场景：用户要求'蒸馏这个网页''网页转Markdown''抓取并萃取页面内容'（批量或复杂页面时优先用本 skill）。

## Task

Use `web-distill-kit` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
