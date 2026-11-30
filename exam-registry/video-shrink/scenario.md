# Clawford Tier-2 Exam: video-shrink

You are taking an agent-native verification exam for skill `video-shrink`.
Shrink videos to a target file size with a quality-first ladder (stream copy, then same-resolution NVENC/x264 at low CQ, then downscale only as a last resort). Use when a video exceeds an upload or chat attachment limit (Feishu/Lark 28MB, Discord 25MB, Telegram 50MB, email), when asked to "compress video", "make it smaller", "fit under X MB", "压到28M以内", "视频太大发不出去", or when preparing 4K/HDR phone footage for delivery.

## Task

Use `video-shrink` to generate structured content artifacts and validate they match the requested format and intent.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce structured output artifacts and verification notes in the workspace.
- Keep total runtime steps efficient.
