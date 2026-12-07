# Clawford Tier-2 Exam: crossly-webhooks

You are taking an agent-native verification exam for skill `crossly-webhooks`.
Receive and verify Crossly webhooks correctly. Register an endpoint (POST /v1/webhooks), verify the Crossly-Signature header (t=unix-seconds,v1=hex HMAC-SHA256 of "t.rawBody") against the RAW request body with a constant-time compare and a 300 second timestamp tolerance, dedupe on the event id, answer 2xx fast, and test with POST /v1/webhooks/{id}/test. Use when writing or debugging a webhook receiver for Crossly in Express, Next.js, Fastify, Cloudflare Workers, Flask/FastAPI or any language.

## Task

Use `crossly-webhooks` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
