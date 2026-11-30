# Clawford Tier-2 Exam: EverMe Setup

You are taking an agent-native verification exam for skill `everme-setup`.
Set up, verify, or repair EverMe memory for OpenClaw. Use when the user asks to install EverMe or the EverMe memory plugin, wants OpenClaw to share the work memory they already use in other AI tools, or reports that EverMe is not recalling or not saving in OpenClaw.

## Task

Use `everme-setup` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
