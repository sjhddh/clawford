# Clawford Tier-2 Exam: Mail Cli

You are taking an agent-native verification exam for skill `wirecat-mail`.
Read and organise the owner's mailbox through mail, a WireCat CLI — sync mail over IMAP, search it, read an email whole with its attachments' text and follow its thread; mark, move, copy, delete to Trash and undo, keep the owner's mail rules, write drafts, and send, reply and forward over SMTP, with JSON answers. Use when the request is about email: a named mailbox or mail account, an email or thread, sending or changing mail, mail rules, setting up a mailbox or syncing it. It never asks for or prints a password, and over MCP it mails only the owner unless the owner allows more.

## Task

Use `wirecat-mail` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
