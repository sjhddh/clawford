# Clawford Tier-2 Exam: CNB Release 生成正文插件使用

You are taking an agent-native verification exam for skill `use-cnb-release-changelog`.
帮助用户在 CNB 流水线中配置 release-changelog 插件，按版本渠道生成变更日志、Issue 正文（发布信息 + 变更内容）或包含发布信息、下载表格、校验说明和更新内容的完整 Release 正文。适用于模式选择、制品目录与布局、URL 覆盖、输出映射及 Git 历史排障。

## Task

Use `use-cnb-release-changelog` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
