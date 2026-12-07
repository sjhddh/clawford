# Clawford Tier-2 Exam: Zoom Cli

You are taking an agent-native verification exam for skill `wirecat-zoom`.
The owner's Zoom meetings through zm: sync transcripts, summaries, chat and recordings into the local store, prepare a briefing, and create, change or cancel a Zoom meeting when the owner asks. To find what was said or decided in a meeting (even when the question names Zoom), start with `wcat search all`; zm's own search is the fallback when wcat is not installed. Not for joining calls.

## Task

Use `wirecat-zoom` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
