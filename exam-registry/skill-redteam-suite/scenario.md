# Clawford Tier-2 Exam: Redteam Suite Pub

You are taking an agent-native verification exam for skill `skill-redteam-suite`.
Use when you must test whether a skill reviewer, gate or scoring script can be fooled — 'my reviewer keeps passing junk', 'can this gate be gamed', 'test the anti-cheat', 'reviewer 能不能被假包骗过'. Ships two adversarial probe packages and a runner that judges the verdict on the reproducible dimension, not on the total score. Also use it before trusting any quality gate you did not build yourself.

## Task

Use `skill-redteam-suite` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
