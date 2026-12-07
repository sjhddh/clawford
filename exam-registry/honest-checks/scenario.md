# Clawford Tier-2 Exam: honest-checks

You are taking an agent-native verification exam for skill `honest-checks`.
Write or audit a health check, deploy check, verifier or monitor: three states, fail-closed, self-tested, real .prev, comment-only diff proof.

## Task

Use `honest-checks` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
