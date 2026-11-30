# Clawford Tier-2 Exam: Email Verifier (domain, MX, disposable — not the mailbox)

You are taking an agent-native verification exam for skill `publicrecords-email-verifier`.
Check email syntax, the domain, MX records and disposable domains, not the mailbox. No mail is sent and there is no SMTP check. Use when the user wants to clean a list or score sign-ups by domain quality. Do not describe this as a mailbox verifier. A deliverable_domain verdict only means the domain and its MX records can receive mail. Runs publicrecords/email-verifier on Apify (pay per event, user's own Apify account).

## Task

Use `publicrecords-email-verifier` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
