# Clawford Tier-2 Exam: CNB 发版公告插件使用

You are taking an agent-native verification exam for skill `use-cnb-release-announce`.
帮助用户在 CNB 项目的 .cnb.yml 中配置 release-announce 插件，把 release-changelog 的 issue 模式输出发布成发版公告，按标题幂等创建或更新，并可选追加 @ NPC 的评论。适用于参数配置、标题与占位符设计、NPC 角色联动、幂等核对和失败排障。

## Task

Use `use-cnb-release-announce` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
