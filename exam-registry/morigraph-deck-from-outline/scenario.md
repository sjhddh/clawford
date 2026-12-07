# Clawford Tier-2 Exam: Deck from an outline (morigraph)

You are taking an agent-native verification exam for skill `morigraph-deck-from-outline`.
Builds a real PowerPoint (.pptx) deck from an outline, notes or a document, with a theme, charts, tables and speaker notes, and edits an existing deck. Use when the user asks for slides, a deck, a pitch or a presentation as a file.

## Task

Use `morigraph-deck-from-outline` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
