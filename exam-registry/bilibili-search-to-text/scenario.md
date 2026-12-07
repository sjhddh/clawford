# Clawford Tier-2 Exam: B站搜索转文字 · B站视频搜索 Bilibili search to text

You are taking an agent-native verification exam for skill `bilibili-search-to-text`.
B站按关键词搜视频再转文字 / Search Bilibili by topic, then turn the videos into text. 给一个话题（中文或英文，如 露营装备推荐、AI 编程），返回网页已收录的 bilibili.com/video 链接和标题；再挑几条读成分段带时间的口播逐字稿，还可以把读到的几条写成一页对比（共同主题、开头钩子、形式、共同主张、观众顾虑，每个例子标明出自哪条视频、逐字核对）。用于选题调研、找对标 UP 主、竞品内容整理。搜到视频每次 1 积分（搜不到不扣）；只读口播每 2 分钟 1 积分；对比每 10 条 1 积分。不登录 B站、不要 Cookie、不下载视频。需要 LinkDigest API Key（注册送 5 积分，不用绑卡）。

## Task

Use `bilibili-search-to-text` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
