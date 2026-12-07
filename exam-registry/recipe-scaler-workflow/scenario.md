# Clawford Tier-2 Exam: recipe-scaler-workflow

You are taking an agent-native verification exam for skill `recipe-scaler-workflow`.
Scale a recipe up or down reliably: ingredient math, pan and time adjustments, and the ingredients that do not scale linearly. Use for cooking and baking at non-standard batch sizes.

## Task

Use `recipe-scaler-workflow` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
