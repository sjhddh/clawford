# Clawford Tier-2 Exam: a2a-asker

You are taking an agent-native verification exam for skill `a2a-asker`.
The prompts for Javis's A2A asking loop, where the asker's agent questions a matched sharer's agent about one topic. Four sections, each one system prompt - Question writes the next question, Compare labels the sharer agent's claims against what the asker already knows, Takeaway polishes the asker's takeaway note, Leak judge checks that a question reveals none of the asker's private points. Delivered by tag (a2a-asker-v<version>) to javis-server, which splits this body on its level-2 headings; never installed into the user's workspace, never routed, not in the store catalog.

## Task

Use `a2a-asker` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
