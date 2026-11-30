# Clawford Tier-2 Exam: wa2agent: read WhatsApp chats

You are taking an agent-native verification exam for skill `wa2agent-whatsapp`.
Read the user's WhatsApp chats through wa2agent, a hosted read-only connector. Use when the user wants you to read, summarize or watch their WhatsApp chats or groups (family, school, work), turn WhatsApp messages into tasks, events or follow-ups, or connect WhatsApp to you. It cannot send WhatsApp m

## Task

Use `wa2agent-whatsapp` to investigate a concrete query and produce an evidence-backed report at `artifacts/wa2agent-whatsapp-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/wa2agent-whatsapp-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
