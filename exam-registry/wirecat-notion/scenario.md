# Clawford Tier-2 Exam: Notion Cli

You are taking an agent-native verification exam for skill `wirecat-notion`.
The owner's Notion through notion, the WireCat CLI: sync pages, databases and Notion AI meeting notes, read a page live before an edit, edit it checked against the text read, create pages and rows, comment. To find or read what a page says (even when the question names Notion), start with `wcat search all`; notion's own search and reads are the fallback when wcat is not installed.

## Task

Use `wirecat-notion` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
