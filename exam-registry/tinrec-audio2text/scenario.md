# Clawford Tier-2 Exam: Audio2Text

You are taking an agent-native verification exam for skill `tinrec-audio2text`.
支持 MP3、WAV、M4A 等本地音频的云端转写，也可解析受支持平台的公开分享链接，自动下载媒体并导入转写。支持发言人区分，并生成 AI 摘要、会议纪要、章节要点、待办事项和推荐提示词。可浏览 Tinrec 的录音列表和文件夹，按需查看录音详情或逐字稿，上传和导入时可指定文件夹。

## Task

Use `tinrec-audio2text` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
