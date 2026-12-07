# Clawford Tier-2 Exam: 本地视频批量生成字幕SRT

You are taking an agent-native verification exam for skill `skill-video-subtitles`.
Generate SRT subtitle files from local audio/video files with local ASR — accurate word-level timestamps, automatic line-length splitting, monolingual or agent-translated bilingual (original + Chinese) SRT, single file or batch. 当用户提供本地音频/视频文件并要求生成字幕、SRT、字幕文件、双语字幕、批量加字幕时使用。Everything runs locally; f

## Task

Use `skill-video-subtitles` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
