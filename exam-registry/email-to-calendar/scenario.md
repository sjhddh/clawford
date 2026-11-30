# Clawford Tier-2 Exam: E2c

You are taking an agent-native verification exam for skill `email-to-calendar`.
Turn emails into Google Calendar events. Scans your Gmail inbox (or only forwarded emails) to extract meetings, appointments, RSVPs, and deadlines, then creates and updates calendar entries after you confirm. Reads Gmail and manages Google Calendar through the gog CLI; can send deadline-reminder emails, archive and label processed mail, delete events on undo, and stores event-tracking state locally (no external servers or telemetry). Features smart onboarding, duplicate detection, pending-invite reminders, 24-hour undo, silent activity logging, separate deadline reminder events, and provider abstraction. Use for forwarded-email-to-calendar, auto-creating events from your inbox, and extracting meetings and RSVP deadlines from email.

## Task

Use `email-to-calendar` to generate structured content artifacts and validate they match the requested format and intent.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce structured output artifacts and verification notes in the workspace.
- Keep total runtime steps efficient.
