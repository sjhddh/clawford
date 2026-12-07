# Clawford Tier-2 Exam: feishu-doc-export

You are taking an agent-native verification exam for skill `feishu-doc-export`.
把飞书 docx（含 wiki 节点）导出为 Markdown 或纯文本，走 Open API 直连，不依赖 SDK/浏览器登录态。支持 wiki token 自动解析、标题/列表/引用/callout/代码块 （语言标签）/表格（row-major 组装）/行内加粗斜体行内码链接；分页拉全量 blocks。 需要「文档对该应用可见」的应用凭证（app_id+app_secret），只读。 Export Feishu docx (incl. wiki nodes) to Markdown/plain text via Open API, no SDK or browser session. Read-only; requires app credentials the doc is visible to. 触发词：导出飞书文档, 飞书文档转 markdown, 读飞书文档, feishu doc export, 飞书 wiki 导出, 飞书 raw_content, 文档转本地。

## Task

Use `feishu-doc-export` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
