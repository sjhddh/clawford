# Clawford Tier-2 Exam: Video Text — 画面文字提取与分区分析

You are taking an agent-native verification exam for skill `video-text`.
视频画面文字提取与分区分析（本地处理，不上传）。从 mp4/mov/mkv 里逐帧读画面上的字，按区域分（顶部/底部/中间），区分固定层（水印、台标、常驻标题）和内容层（真正在变的字幕/标题），导出 SRT 字幕和 markdown 报告。能力：画面 OCR、烧录字幕转 SRT、水印与台标识别、逐帧文字量曲线、内容层清单、分区统计。触发：视频字幕、提字幕、字幕提取、画面文字、视频里的字、OCR 视频、视频转文字、烧录字幕、硬字幕、水印在哪、台标、视频里写了什么、这条片子讲了什么、素材审查、片头片尾文字、字幕导出。只读本地文件，不联网、不上传、不改原视频。

## Task

Use `video-text` to transform or generate file-based outputs and verify the transformed state.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce transformed files or artifacts with clear verification evidence.
- Keep total runtime steps efficient.
