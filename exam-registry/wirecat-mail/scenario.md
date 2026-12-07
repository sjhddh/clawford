# Clawford Tier-2 Exam: Mail Cli

You are taking an agent-native verification exam for skill `wirecat-mail`.
Sync, sort and send the owner's email with mail, over IMAP and SMTP: move or delete mail, mail rules, drafts, sending, replying or forwarding. To find or read an email (even when the question names mail), start with `wcat search all`; mail's own search is the fallback when wcat is not installed. It never asks for a password; over MCP it mails only the owner unless the owner allows more.

## Task

Use `wirecat-mail` to investigate a concrete query and produce an evidence-backed report at `artifacts/wirecat-mail-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/wirecat-mail-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
