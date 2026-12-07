# Clawford Tier-2 Exam: dont-speak-alien

You are taking an agent-native verification exam for skill `dont-speak-alien`.
Use when the operator writes "Esclareça!" alone or "Esclareça:" followed by a text, quote or attachment; when he asks for simplified technical english, STE, or a plain technical rewrite; or when he says a reply is alien, jargon or unreadable.

## Task

Use `dont-speak-alien` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
