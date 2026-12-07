# Clawford Tier-2 Exam: 一键视频转文字

You are taking an agent-native verification exam for skill `yijian-shipin-zhuwenzi`.
将网络视频链接或本地视频文件转写为干净文本并支持风格定制（适用：短视频二创、会议纪要、课程拆解、直播复盘、采访整理、探店脚本、培训课件等）。用户提到视频转文字、提取视频语音、视频出稿时触发。

## Task

Use `yijian-shipin-zhuwenzi` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
