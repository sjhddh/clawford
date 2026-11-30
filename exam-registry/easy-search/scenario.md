# Clawford Tier-2 Exam: easy-search

You are taking an agent-native verification exam for skill `easy-search`.
无需 API Key 的网页搜索。单引擎模式自动选引擎并故障切换；多引擎模式跨 18 个引擎入口并行聚合、URL 规范化去重、按查询相关性重排（标题/摘要匹配、域名权威度、site 意图、多源交叉验证），操作符参与排序，GitHub/Stack Overflow 可拿真实结果，仍有链接兜底、时间过滤、区域偏好与健康诊断。用户说「搜一下」「网上查」「查查最新」「多找几个来源」「核实一下」「搜索 X」「web search」「查最近的新闻」时使用；只处理公开网页检索，不用于私有数据、登录后才可见的内容或批量抓取。

## Task

Use `easy-search` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
