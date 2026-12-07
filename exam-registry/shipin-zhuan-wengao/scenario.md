# Clawford Tier-2 Exam: 视频转文稿

You are taking an agent-native verification exam for skill `shipin-zhuan-wengao`.
调用千问大模型，将网络视频链接或本地视频文件快速转写为干净文本——自动剔除语气词、口误与重复台词等，并支持按需定制文案风格。覆盖短视频二创、会议纪要、课程拆解、直播复盘、采访整理等视频内容场景。

## Task

Use `shipin-zhuan-wengao` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
