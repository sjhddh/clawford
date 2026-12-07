# Clawford Tier-2 Exam: parole

You are taking an agent-native verification exam for skill `parole`.
Keep real API keys away from AI agents with Parole (fake keys for agents, a sandbox, a proxy that adds the real key only for the right API, Touch ID for risky calls) and answer which APIs are quantum-safe. Use when the user pastes or offers to paste an API key, asks the agent to read or edit .env, gets a 401 or invalid_api_key, asks "is my key safe" or how to rotate a leaked key, is about to commit, push or send text that may contain a key, sees a Parole block or proxy error, has parole_ fake keys in .env, wants to protect keys or .env from an AI agent, or asks about post-quantum or harvest-now-decrypt-later risk to API keys. Not for business "secrets", and not for designing an API's own key system.

## Task

Use `parole` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
