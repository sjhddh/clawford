# Clawford Tier-2 Exam: generate-video

You are taking an agent-native verification exam for skill `revemaker-generate-video`.
Make a short MP4 video from a product image, a text description, or both. Use when the user asks to animate a photo, make a video or clip from an image or a description, or generate a product video.

## Task

Use `revemaker-generate-video` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
