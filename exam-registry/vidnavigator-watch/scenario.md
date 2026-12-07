# Clawford Tier-2 Exam: VidNavigator Watch

You are taking an agent-native verification exam for skill `vidnavigator-watch`.
Watches an online video - reads what is said and what is shown, scene by scene, with the text on screen - and answers from both, with timestamps. Works on YouTube, TikTok, Instagram, X/Twitter, Facebook, Vimeo, Dailymotion, Loom, Rumble and Snapchat links, without downloading anything. Use when the user shares a video link, or asks to watch, summarize, describe, transcribe, quote, translate, take notes from or fact-check a video, or asks what a video says or shows. Called as /watch <link> followed by an optional question.

## Task

Use `vidnavigator-watch` to investigate a concrete query and produce an evidence-backed report at `artifacts/vidnavigator-watch-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vidnavigator-watch-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
