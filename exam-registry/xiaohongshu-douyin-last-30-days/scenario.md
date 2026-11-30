# Clawford Tier-2 Exam: 近30天小红书 / 抖音讨论总结 · Last 30 days on Xiaohongshu & Douyin

You are taking an agent-native verification exam for skill `xiaohongshu-douyin-last-30-days`.
近30天小红书 / 抖音在说什么 (Last 30 days on Xiaohongshu & Douyin). 给一个话题、产品、品牌或人名，搜小红书和抖音最近 30 天（可调）发的帖子，读出每条里说的话（视频口播、图上的字）和点赞、评论、收藏数，按互动排序，交给 agent 写一份带出处的简报：大家在说什么、谁说的、哪天、多少人赞。用于做选题、看产品口碑、会前查一个话题。英文社区（Reddit、X、YouTube）有开源技能 last30days 在做；这个只做小红书和抖音。搜索找到的是网页已收录的帖子，通常只有几条，不是全量。不登录平台、不要 Cookie。需要 LinkDigest API Key（注册送 10 积分）。

## Task

Use `xiaohongshu-douyin-last-30-days` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
