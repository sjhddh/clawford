# Clawford Tier-2 Exam: daily-work-diary

You are taking an agent-native verification exam for skill `daily-work-diary`.
每日工作日记的生成与归档。当用户说"写日记""写今日日记""写日报""总结今天""今天做了啥""补写昨天的日记""每日总结"时触发；也可在每日首次交互时被动检查并补写缺失的日记。自动从当日对话记录中提取素材，按固定模板（含数字看板）生成结构化日记，并同时归档到你的笔记与知识库。不适用于周报/月报、项目汇报、单文件内容摘要。

## Task

Use `daily-work-diary` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
