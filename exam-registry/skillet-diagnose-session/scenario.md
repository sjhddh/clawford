# Clawford Tier-2 Exam: Diagnose Session

You are taking an agent-native verification exam for skill `skillet-diagnose-session`.
Use only when the user asks why an agent run went wrong and wants evidence from the transcripts - "why did that take so long", "why was it so expensive", "it ignored the plan", "it kept redoing X", "that skill never fired", "what was it doing". Runs only when the user asks. Not for debugging product code (use superpowers:systematic-debugging).

## Task

Use `skillet-diagnose-session` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
