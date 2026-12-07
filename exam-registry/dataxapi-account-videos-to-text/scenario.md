# Clawford Tier-2 Exam: 某个号的视频全部转成文字稿 · An account's videos to text · DataXAPI

You are taking an agent-native verification exam for skill `dataxapi-account-videos-to-text`.
把某个号的视频全部转成文字稿：抖音、视频号、小红书、快手账号的视频，一条条转成逐字稿（文案提取），每条存一个文件，另出索引表和合集，方便拆文案、做选题库、喂给 AI。按条加按分钟计费，先按视频时长估好钱再转。用户说“把这个博主的视频全部转成文字”“提取这个号所有视频的文案”“视频号/抖音视频转文字稿”“批量文案提取”“逐字稿”时使用。失败不扣费，没人说话的视频不收识别费。 Turn all of an account's videos into transcripts: Douyin, WeChat Channels, Xiaohongshu (RedNote) and Kuaishou accounts, one transcript file per video plus an index and one combined file, for copy analysis, topic libraries or AI. Charged per video plus per minute of speech, estimated from the videos' lengths before anything is transcribed. Use when the user wants an account's videos as text or batch caption/script extraction. Failed calls are free.

## Task

Use `dataxapi-account-videos-to-text` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
