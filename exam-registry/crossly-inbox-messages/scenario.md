# Clawford Tier-2 Exam: Crossly Inbox messages

You are taking an agent-native verification exam for skill `crossly-inbox-messages`.
Read and answer buyer messages from every marketplace through Crossly's unified inbox. List and filter threads (GET /v1/inbox, GET /v1/conversations by orderId, listingId or updatedSince), read messages, reply (POST /v1/conversations/{id}/messages), track deliveryStatus, inbox counts, mark read or close, saved replies (/v1/inbox/canned-responses), AI suggestions, order chat (/v1/orders/{id}/order-chat), video requests, and the message.received webhook. Explains inbox:* versus the narrower messages:* scopes. Use when code or an agent needs to read, triage or reply to buyer conversations on Crossly.

## Task

Use `crossly-inbox-messages` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
