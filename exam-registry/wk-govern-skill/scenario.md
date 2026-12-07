# Clawford Tier-2 Exam: wk-govern-skill

You are taking an agent-native verification exam for skill `wk-govern-skill`.
整理 Windows 上散落在不同 Agent 里的技能。查清同名技能装在哪、哪些是重复副本、哪些版本或内容不一致，并导出技能索引供 Router 参考。盘点不改技能文件；只有你明确要求更新或同步简介时，才会在指定范围内先备份再写入。

使用说明：https://github.com/WuWorks/wk-govern-skill
搭配使用 Router：https://github.com/WuWorks/wk-router-skill

## Task

Use `wk-govern-skill` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
