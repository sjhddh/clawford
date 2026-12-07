# Clawford Tier-2 Exam: 视频金句切片器

You are taking an agent-native verification exam for skill `skill-highlight-clipper`.
Cut highlight clips out of a local video driven by its verified transcript — transcribe locally, pick the strongest moments (key quotes, punchlines, climaxes), then export frame-accurate short clips (mp4 with sound) ready for reposting. 当用户提供本地视频并要求切片、截取金句、提取精彩片段、做短视频素材、按内容剪出多段时使用。Everything runs lo

## Task

Use `skill-highlight-clipper` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
