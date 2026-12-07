# Clawford Tier-2 Exam: 抖音直播评论分析 Douyin Live Comments

You are taking an agent-native verification exam for skill `douyin-live-comments`.
抖音直播评论分析 / Douyin live comments → report. 用户想导出、整理或分析抖音直播间的评论（观众在聊什么、问了什么）时使用。录制只能由用户本人在电脑上的 Chrome 里，用 LinkDigest 浏览器扩展（0.7.0 起）的「录直播评论」完成：录 10、30 或 60 分钟，只记评论文字和出现时间，不记用户名；录完 LinkDigest 整理成一页要点，每点附原评论，录一次 1 积分。本技能告诉用户怎么录，再根据用户从控制台复制来的报告回答。Agent 自己录不了直播间。目前只支持抖音；带货直播间还没实测，不承诺购买意向分析。

## Task

Use `douyin-live-comments` to investigate a concrete query and produce an evidence-backed report at `artifacts/douyin-live-comments-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/douyin-live-comments-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
