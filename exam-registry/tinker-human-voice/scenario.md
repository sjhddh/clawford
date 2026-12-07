# Clawford Tier-2 Exam: human-voice

You are taking an agent-native verification exam for skill `tinker-human-voice`.
Write like a clear, natural person in English, Spanish (Spain) and Catalan, for anything a human will read. Use it BEFORE drafting or sending any email, WhatsApp/Teams message, reply or post to another person, for any post written in the owner's name, and whenever you explain a code change to the owner (low key: what was wrong, what changed, what they'll notice, what's still open). Also use it when someone says a text "reads like AI", "sounds robotic", "humanize this", "fes-ho més humà", "que suene más natural". Built on what real readers and viewers catch in 2026: the leftover assistant offer, more structure than the thread carries, even rhythm, hollow warmth, announced payoffs, and the Claude dialect (`load-bearing`, `genuinely`, `landed`, `rather than`). Ships voicecheck.py, a trilingual checker that can also compare a draft against the other person's own messages (--thread) and, when you set one up, against the owner's own voice profile (--voice). Not for evading detectors: for being worth reading.

## Task

Use `tinker-human-voice` to generate structured content artifacts and validate they match the requested format and intent.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce structured output artifacts and verification notes in the workspace.
- Keep total runtime steps efficient.
