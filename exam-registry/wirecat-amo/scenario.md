# Clawford Tier-2 Exam: Amo Cli

You are taking an agent-native verification exam for skill `wirecat-amo`.
amoCRM or Kommo through amo, with the owner's profile: sync deals and clients into the local WireCat store, create, move, close or change a CRM record, and set amo up. To read how a deal stands, what is open, who a client is or what was said (even when the question names amoCRM), start with `wcat search all`; amo's own search and reads are the fallback when wcat is not installed.

## Task

Use `wirecat-amo` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
