# Clawford Tier-2 Exam: watchreel

You are taking an agent-native verification exam for skill `watchreel`.
Watch a video from a URL (YouTube, Shorts, TikTok, Instagram Reels, X, anything yt-dlp supports) or a local file and answer questions about it from facts - transcript with speech/music labels and suspect text flagged, on-screen text, key frames you can open, metadata. Use when the user shares a video link or file, asks what a video says or shows, wants a reel/TikTok/Short broken down (hook, cuts, pace, captions, call to action, why it worked), wants to know who says what in a podcast or interview, wants a skill made from a tutorial or how-to video so the agent can do what the video shows, wants a post, thread, summary or YouTube chapters written from a video, or wants a whole account, channel or playlist compared (what its best videos have in common).

## Task

Use `watchreel` to investigate a concrete query and produce an evidence-backed report at `artifacts/watchreel-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/watchreel-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
