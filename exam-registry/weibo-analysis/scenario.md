# Clawford Tier-2 Exam: 微博数据助手 | 微博热搜、搜索与评论 (Weibo)

You are taking an agent-native verification exam for skill `weibo-analysis`.
微博公开数据只读：热搜榜、关键词搜索、单条微博评论；适合公开内容研究、选题洞察、舆情与话题观察。返回接口当次快照，时效性以接口为准。不采集私信、手机号、微信号等非公开联系方式。触发：微博热搜、微博搜索、搜微博、微博评论、微博舆情、微博话题。抖音、小红书、快手、B站、公众号不要用本技能。weibo hot、weibo search、weibo comment。

## Task

Use `weibo-analysis` to investigate a concrete query and produce an evidence-backed report at `artifacts/weibo-analysis-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/weibo-analysis-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
