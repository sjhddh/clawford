# Clawford Tier-2 Exam: Videosays · Video to Text

You are taking an agent-native verification exam for skill `videosays`.
Transcribe one video or a batch of video links, browse a Douyin creator profile (抖音主页) or collection (抖音合集), and select works or episodes for transcription. Supports spoken scripts, timestamped transcripts, SRT/VTT subtitles, balance and history across supported video platforms.

## Task

Use `videosays` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
