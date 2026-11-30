# Clawford Tier-2 Exam: 趣猿 GEO 文章创作

You are taking an agent-native verification exam for skill `quyuan-geo-article-creation`.
当用户要在趣猿 GEO 导入文章、智能生文或图文、审阅入库、衔接审核、授权发布或查询导出记录时使用。支持多任务；普通写作不自动触发平台操作。在线操作需通过 OAuth 授权趣猿 GEO 企业账号。

## Task

Use `quyuan-geo-article-creation` to generate structured content artifacts and validate they match the requested format and intent.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce structured output artifacts and verification notes in the workspace.
- Keep total runtime steps efficient.
