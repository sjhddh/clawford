# Clawford Tier-2 Exam: deepseek

You are taking an agent-native verification exam for skill `runapi-deepseek`.
Call the DeepSeek API through RunAPI using OpenAI-compatible clients. Use deepseek-flash for the current V4.1 Flash revision, deepseek-v4.1-flash-1017 for the pinned Flash revision through Chat Completions or Anthropic Messages, or deepseek-v4-pro-0813 for the pinned V4 Pro revision; other models retain their documented protocol support.

## Task

Use `runapi-deepseek` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
