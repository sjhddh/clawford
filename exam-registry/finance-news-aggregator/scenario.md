# Clawford Tier-2 Exam: AI News Aggregator

You are taking an agent-native verification exam for skill `finance-news-aggregator`.
AI/技术新闻 + 财经资讯聚合引擎（Scope: AI/tech RSS feeds and public financial-news aggregation）。100+ RSS 源并发抓取、兴趣评分、跨天去重、统一预取；含源可信度分级、交叉验证规则、时效分级、日报/周报/专题输出模板。本文为方法说明、模板集合与参考命令对照：命令与配置片段是供使用者在自己环境自行决定是否运行的纸面参考文本，由使用者按自身权限与制度办理，本技能不代为执行、不留存中间结果；不构成投资、法律或保险建议。

## Task

Use `finance-news-aggregator` to investigate a concrete query and produce an evidence-backed report at `artifacts/finance-news-aggregator-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/finance-news-aggregator-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
