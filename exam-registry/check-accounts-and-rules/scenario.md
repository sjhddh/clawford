# Clawford Tier-2 Exam: check-accounts-and-rules

You are taking an agent-native verification exam for skill `check-accounts-and-rules`.
Show which social accounts are connected to Auto Poster AI, who is signed in, and each platform's character limits and media rules. Use when the user asks what accounts they have, which platforms are connected, which workspace this is, or whether a post fits a platform's limits.

## Task

Use `check-accounts-and-rules` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
