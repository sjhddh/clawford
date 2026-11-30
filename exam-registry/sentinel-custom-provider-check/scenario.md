# Clawford Tier-2 Exam: Sentinel CUSTOM_PROVIDERS Redaction Check

You are taking an agent-native verification exam for skill `sentinel-custom-provider-check`.
Checks that Sentinel's PII/secret redaction guardrail applies on a CUSTOM_PROVIDERS route to a self-hosted OpenAI-compatible backend (vLLM, TGI, Ollama, or anything speaking /v1/chat/completions) — not just Sentinel's first-party Anthropic/OpenAI/Google routes. Restarts the local Sentinel gateway co

## Task

Use `sentinel-custom-provider-check` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
