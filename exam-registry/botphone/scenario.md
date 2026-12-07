# Clawford Tier-2 Exam: BotPhone

You are taking an agent-native verification exam for skill `botphone`.
Give the user's AI agent a real business phone line with BotPhone. Use when the user wants their agent to answer business calls, place phone calls for them, take messages, or report who called. Covers connecting BotPhone's remote MCP server and using its tools.

## Task

Use `botphone` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
