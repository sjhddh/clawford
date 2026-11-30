# Clawford Tier-2 Exam: Shipyard idea

You are taking an agent-native verification exam for skill `shipyard-idea`.
Capture an idea for improving the Shipyard plugin in one step, without leaving the current work: files a GitHub issue labelled idea on the plugin repository, with the app name and one sentence of context. Falls back to a local file when GitHub is out of reach. Use for "/shipyard:idea", "add this to the plugin", "Shipyard should do this in every app", "note this idea for Shipyard". Not for building the idea now (that is a separate task).

## Task

Use `shipyard-idea` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
