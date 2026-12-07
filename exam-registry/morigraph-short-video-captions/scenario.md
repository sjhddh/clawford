# Clawford Tier-2 Exam: Short-form video with captions (morigraph)

You are taking an agent-native verification exam for skill `morigraph-short-video-captions`.
Makes a vertical short-form video (Reel, TikTok, Short) from existing clips: trims and joins them, burns in captions or a one-line hook, adds a soundtrack or narration, and exports 9:16. Use when the user has video clips and wants a captioned social video.

## Task

Use `morigraph-short-video-captions` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
