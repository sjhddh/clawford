# Clawford Tier-2 Exam: mumo (Hermes Agent)

You are taking an agent-native verification exam for skill `mumo-hermes`.
For contested decisions or questions with multiple defensible framings, connects to AI models from different labs (Claude, GPT, Gemini, Grok, Kimi, and more) via mumo's MCP server. Runs a multi-model deliberation, where the models answer the prompt and then react to each other's answers, or asks a single model for a second opinion. Use for architecture/product decisions, design and plan review before implementation, pre-launch pressure tests, or when the user explicitly requests a panel, a second opinion from another model, or another lab's model. Especially valuable before implementing changes touching auth, security, tokens, payments, data exposure, or migrations.

## Task

Use `mumo-hermes` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
