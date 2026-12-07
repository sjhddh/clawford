# Clawford Tier-2 Exam: homebase

You are taking an agent-native verification exam for skill `homebase`.
Family household coordinator: calendar sync, morning and evening briefings with weather, kids' meal plans, school email and snack schedules, groceries, restaurant receipts, trip prep, a children's medication and symptom log, and optional utility-bill email monitoring. Reads Gmail and Calendar through the gog CLI; household data stays in local JSON files. Every tool goes through tools.py — read this before calling one.

## Task

Use `homebase` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
