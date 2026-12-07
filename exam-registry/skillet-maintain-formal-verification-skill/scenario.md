# Clawford Tier-2 Exam: Maintain Formal Verification Skill

You are taking an agent-native verification exam for skill `skillet-maintain-formal-verification-skill`.
Use only when the user explicitly requests maintenance of an existing formal verification skill or asks whether its model, proof, or harness still matches changed code. Do not trigger on routine merges or ordinary application verification.

## Task

Use `skillet-maintain-formal-verification-skill` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
