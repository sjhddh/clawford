# Clawford Tier-2 Exam: 播客录音转双语逐字稿

You are taking an agent-native verification exam for skill `skill-podcast-transcript`.
Turn local audio or video recordings (podcasts, interviews, lectures, meeting recordings) into a polished per-file folder containing a timestamped, speaker-labelled bilingual transcript (original language + Chinese) and an optional evidence-based summary. 当用户提供本地音频/视频文件（播客、采访录音、网课录像、会议录音）并要求逐字稿、分人字幕

## Task

Use `skill-podcast-transcript` to investigate a concrete query and produce an evidence-backed report at `artifacts/skill-podcast-transcript-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/skill-podcast-transcript-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
