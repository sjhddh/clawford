# Clawford Tier-2 Exam: Asterisk Cli

You are taking an agent-native verification exam for skill `wirecat-asterisk`.
Asterisk PBX phone calls through pbx, with the owner's profile: import calls and recordings, transcribe them on this computer, count calls per employee and mark calls. To find what a caller said or who called whom (even when the question names the PBX), start with `wcat search all`; pbx's own search and reads are the fallback when wcat is not installed.

## Task

Use `wirecat-asterisk` to investigate a concrete query and produce an evidence-backed report at `artifacts/wirecat-asterisk-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/wirecat-asterisk-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
