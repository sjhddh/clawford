# Clawford Tier-2 Exam: TikTok追踪数据｜关键词搜索·博主作品·评论取回·公开字段

You are taking an agent-native verification exam for skill `tt-monitor`.
TikTok追踪数据只读技能：关键词搜视频、博主作品、视频评论，输出 JSON，不登录不发布。触发词：TikTok、tiktok、抖音国际版、TikTok搜索、TikTok评论、TikTok博主。用户要查 TikTok 视频、评论、爆款选题、竞品监控、KOL 筛选或评论舆情时使用；抖音、小红书、快手、B站、微博、公众号不要用本技能。

## Task

Use `tt-monitor` to investigate a concrete query and produce an evidence-backed report at `artifacts/tt-monitor-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/tt-monitor-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
