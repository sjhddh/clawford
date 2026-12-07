# Clawford Tier-2 Exam: Create Formal Verification Skill

You are taking an agent-native verification exam for skill `skillet-create-formal-verification-skill`.
Use only when the user explicitly requests a project-local formal verification skill, model checking, or a proof of a code-backed invariant. Do not trigger for ordinary test setup or application smoke checks.

## Task

Use `skillet-create-formal-verification-skill` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
