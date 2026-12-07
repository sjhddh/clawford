# Clawford Tier-2 Exam: 抖音字幕提取 / 口播文案 · Douyin subtitles to text

You are taking an agent-native verification exam for skill `douyin-subtitle-text`.
抖音字幕提取 / 抖音口播文案提取 (Douyin subtitles & speech to text). 用户发来抖音视频链接（douyin.com/video、v.douyin.com 短链或整段分享文字），只要视频里说的话：提字幕、扒口播、拿文案去翻译或改写时使用。抖音不提供字幕文件，这里用语音识别把口播写成文字，每段带开始时间。只读口播、不抽帧，所以最省：每 2 分钟 1 积分，不收基础积分。不登录抖音、不要 Cookie、不下载视频；读不了不扣费。需要 LinkDigest API Key（注册送 10 积分）。

## Task

Use `douyin-subtitle-text` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
