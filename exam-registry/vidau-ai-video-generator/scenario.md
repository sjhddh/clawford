# Clawford Tier-2 Exam: Vidau Video Generator

You are taking an agent-native verification exam for skill `vidau-ai-video-generator`.
Use Vidau Router API to generate short videos, check a video task, or query account credits. Runs in Claude Code, Codex, Cursor, OpenClaw, and other agents that can run Python. Set VIDAU_API_KEY. Get an API Key at https://www.vidau.ai/router/keys. 用户要生成视频、查询视频任务、查询积分，或提到 Vidau、Vidau Router 时使用。不限于 O

## Task

Use `vidau-ai-video-generator` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
