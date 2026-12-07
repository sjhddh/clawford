# Clawford Tier-2 Exam: 视频文字分析大师

You are taking an agent-native verification exam for skill `shipinwenzi-fenxi-dashi`.
视频转文本技能。输入网络视频链接或本地视频文件，输出经语义清洗的干净文稿，支持定制文案风格。覆盖短视频二创、会议纪要、课程拆解、直播复盘、采访整理等场景。用户提到"视频转文字""提取视频语音""视频出稿"时触发。

## Task

Use `shipinwenzi-fenxi-dashi` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
