# Clawford Tier-2 Exam: smoker-pitmaster-planner

You are taking an agent-native verification exam for skill `smoker-pitmaster-planner`.
Low-and-slow BBQ planner that back-plans the whole cook from serve time. Newton-law heating model per meat class (rate scales with mass^-1/3), evaporative stall prediction with wrap-cut math, fuel budget (briquette/lump burn rates), USDA-safe pull temps with carryover, probe-mode ETA fitting from your live thermometer readings. Solves "when do I put the brisket on for Saturday 6PM dinner".

## Task

Use `smoker-pitmaster-planner` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
