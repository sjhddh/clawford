# Clawford Tier-2 Exam: dental-insurance-maximizer

You are taking an agent-native verification exam for skill `dental-insurance-maximizer`.
Use when you have dental insurance and a treatment plan (crowns, root canals, implants, fillings), are deciding whether a plan's premium is worth it, or want to split major work across two plan years — models annual maximums, deductibles, class coinsurance (preventive 100% / basic 80% / major 50%), waiting periods, and missing-tooth clauses, then schedules each procedure into the plan year that minimizes patient out-of-pocket, typically saving $500-$1,500 on a single implant-and-crown sequence versus doing everything in one calendar year.

## Task

Use `dental-insurance-maximizer` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
