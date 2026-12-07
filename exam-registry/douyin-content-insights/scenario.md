# Clawford Tier-2 Exam: 抖音作品洞察

You are taking an agent-native verification exam for skill `douyin-content-insights`.
抖音KOL作品获取工具，输入抖音ID，通过怪奇API实时获取账号基础信息和作品内容列表（最多10000条/次）。当用户提到\\\\\\\\\\\\\\\"获取抖音作品\\\\\\\\\\\\\\\"、\\\\\\\\\\\\\\\"爬取抖音作品列表\\\\\\\\\\\\\\\"、\\\\\\\\\\\\\\\"查看抖音视频\\\\\\\\\\\\\\\"、\\\\\\\\\\\\\\\"抖音内容采集\\\\\\\\\\\\\\\"、\\\\\\\\\\\\\\\"抓取抖音作品\\\\\\\\\\\\\\\"时使用。提供5个能力：①关键词搜索（可按点赞/最新排序、时间窗、时长、图文类型筛选）②博主主页作品抓取 ③单条作品详情（按视频链接或 aweme_id 获取文案、互动与作者）④视频/图文评论抓取 ⑤实时热榜。输出结构化 JSON（含作者、互动数据、标签、链接）。当用户需要搜抖音视频、抓博主作品、看抖音评论、查抖音热榜、做竞品/对标账号监控、短视频选题调研、评论舆情分析、热点追踪、爆款挖掘时使用。触发词：抖音搜索、抖音热榜、抖音评论、抖音作品、博主作品、对标账号、抖音竞品分析、抖音数据分析、短视频运营、抖音舆情监控、抖音热点、舆情监控、热点追踪、爆款挖掘、douyin search、douyin content、douyin post、douyin hot search、douyin comments；评论需求/痛点挖掘见 demand-mining。

## Task

Use `douyin-content-insights` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
