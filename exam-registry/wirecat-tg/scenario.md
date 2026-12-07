# Clawford Tier-2 Exam: Tg Cli

You are taking an agent-native verification exam for skill `wirecat-tg`.
The owner's personal Telegram through tg: bring chats into the local store, send, edit, forward or delete messages, set up and log in. Use to send or change something in Telegram or to sync a chat. To find or read what was said (even when the question names Telegram), start with `wcat search all`; tg's own search and reads are the fallback when wcat is not installed.

## Task

Use `wirecat-tg` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
