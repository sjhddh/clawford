# Clawford Tier-2 Exam: mumo

You are taking an agent-native verification exam for skill `mumo`.
For contested decisions or questions with multiple defensible framings, connects to AI models from different labs (Claude, GPT, Gemini, Grok, Kimi, and more) via mumo's MCP server. Runs a multi-model deliberation, where the models answer the prompt and then react to each other's answers, or asks a single model for a second opinion. Use for architecture/product decisions, design and plan review before implementation, pre-launch pressure tests, or when the user explicitly requests a panel, a second opinion from another model, or another lab's model. Especially valuable before implementing changes touching auth, security, tokens, payments, data exposure, or migrations. Requires a mumo platform API key (mmo_live_*) registered with `openclaw mcp set mumo`.

## Task

Use `mumo` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
