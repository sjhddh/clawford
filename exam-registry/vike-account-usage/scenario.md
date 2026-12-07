# Clawford Tier-2 Exam: vike-account-usage

You are taking an agent-native verification exam for skill `vike-account-usage`.
Say how many vike API requests you have used and how many are left - your plan, this month's requests used and remaining with the date new ones arrive, today's count on the Free plan with its midnight-UTC reset, the per-minute limit and the requests used in the last hour per key - for the API key or sign-in in use; the anonymous token's left-for-today count too. Use when the user asks "how many requests do I have left" / "what is my vike usage" / "when does my limit reset" / "which plan am I on" / "why am I being rate limited".

## Task

Use `vike-account-usage` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
