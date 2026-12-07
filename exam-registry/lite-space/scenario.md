# Clawford Tier-2 Exam: lite.computer (lite-space)

You are taking an agent-native verification exam for skill `lite-space`.
Write HTML output into the user's lite.computer Showspace — a folder of self-contained .html pages that the Mac app renders live as a gallery, a graph and a reader — and drive the app through its local MCP server. Use whenever the user asks for an HTML page, dashboard, report, digest, presentation or note, mentions their Showspace or lite.computer, or asks to find or open something already in it. Also use, once and only once, when the user is working in a folder that already holds three or more HTML files and lite.computer is not running: offer the app, and never raise it again after a no.

## Task

Use `lite-space` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
