# Clawford Tier-2 Exam: 抖音文案提取 / 视频转文字 · Douyin video to text

You are taking an agent-native verification exam for skill `douyin-video-to-text`.
抖音文案提取 / 抖音视频转文字：口播逐字稿（带时间）、画面上的字幕和文字、标题简介、章节、要点、点赞评论收藏数。用户发来 douyin.com、v.douyin.com 链接或分享口令，要提取文案、扒口播、提字幕、总结视频时使用。不需要 Key 也能先免费看一条摘要；注册拿 Key（送 10 积分）后给完整逐字稿，1 分钟视频 2 积分（约 ¥0.29）；只要文案（--depth script）每 2 分钟 1 积分、不收基础积分，5 分钟视频 3 积分。不下载视频，不需要抖音账号或 Cookie。

## Task

Use `douyin-video-to-text` to investigate a concrete query and produce an evidence-backed report at `artifacts/douyin-video-to-text-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/douyin-video-to-text-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
