# Clawford Tier-2 Exam: Whatsapp Cli

You are taking an agent-native verification exam for skill `wirecat-whatsapp`.
The owner's personal WhatsApp through wa, linked as a device: bring chat history in, send, edit or delete messages, link WhatsApp. Use to send or change something in WhatsApp or to sync a chat. To find or read what was said (even when the question names WhatsApp), start with `wcat search all`; wa's own search and reads are the fallback when wcat is not installed.

## Task

Use `wirecat-whatsapp` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
