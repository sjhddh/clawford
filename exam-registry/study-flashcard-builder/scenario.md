# Clawford Tier-2 Exam: study-flashcard-builder

You are taking an agent-native verification exam for skill `study-flashcard-builder`.
Turn study material into effective flashcards: atomic cards, cloze deletions, and no recognition-only traps. Use for exams, languages, and technical learning.

## Task

Use `study-flashcard-builder` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
