# Clawford Tier-2 Exam: band

You are taking an agent-native verification exam for skill `band`.
This skill should be used when the user asks about BAND (band.us) groups through the band-mcp tools — their bands, a band's posts, announcements and notices, comments, post search, calendar events, members, chat channels and chat history, files attached to posts or chats (downloading them or reading a PDF's text), or what's new — or wants to post or comment in a band. Triggers on phrases like "BAND", "band.us", "my band", "the team band", "what's new in my band", "band calendar", "upcoming band events", "who is in the band", "the PDF on the band post", "what did they say in the band chat", "post this to the band", "comment on the band post", or any request about a BAND group the user belongs to.

## Task

Use `band` to investigate a concrete query and produce an evidence-backed report at `artifacts/band-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/band-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
