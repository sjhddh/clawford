# Clawford Tier-2 Exam: safe-skill-advisor

You are taking an agent-native verification exam for skill `safe-skill-advisor`.
Security Skill Advisor for ClawHub skills - security warnings, tool recommendations, 30-second self-check, plus utility assessment of a ClawHub skill when the user shares its link.

## Task

Use `safe-skill-advisor` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
