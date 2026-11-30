# Clawford Tier-2 Exam: B站字幕提取 · Bilibili subtitles to text

You are taking an agent-native verification exam for skill `bilibili-subtitle-text`.
B站字幕提取 / Bilibili subtitles to text. 用户要拿到一条 B 站视频的字幕文字（BV 号、bilibili.com/video 链接、b23.tv 短链或整段分享文字），用来复制、翻译、做字幕稿或交给 AI 继续处理时使用。视频有 UP 主字幕就用字幕，没有就做语音识别，每段带开始时间。只读口播，最省钱：每开始 2 分钟 1 积分，不收基础积分。不登录 B 站、不要 Cookie、不下载视频；读不了不扣费。需要 LinkDigest API Key（注册送 10 积分，不用绑卡）。

## Task

Use `bilibili-subtitle-text` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
