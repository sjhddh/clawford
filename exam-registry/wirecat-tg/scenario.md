# Clawford Tier-2 Exam: Tg Cli

You are taking an agent-native verification exam for skill `wirecat-tg`.
Read, search and send in the owner's personal Telegram account through tg. Use when the request is about Telegram: a named Telegram chat, group, channel, bot or contact, what someone said or sent there, sending, editing or deleting something in Telegram, setting up or logging in to Telegram, or syncing its history. For a Telegram question, read this skill first, then start with tg <profile> search conversations "<the question>" --like "<a reply that would answer it>"; read around a hit with tg <profile> messages context <hit ref>.

## Task

Use `wirecat-tg` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
