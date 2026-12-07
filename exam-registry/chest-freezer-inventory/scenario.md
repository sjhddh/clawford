# Clawford Tier-2 Exam: chest-freezer-inventory

You are taking an agent-native verification exam for skill `chest-freezer-inventory`.
FIFO discipline for the chest freezer black hole — layer-aware inventory (top/middle/bottom, because that's how chest freezers actually stratify), USDA quality-clock aging per food class (ground meat 4 mo vs whole poultry 12 mo vs fatty fish 3 mo), USE-FIRST/BURN RISK verdicts on every item, dig lists that tell you what you'll have to excavate past, a dated FIFO week menu, consumption logging, and a stats mode that prices the food at risk in dollars and schedules the annual defrost day.

## Task

Use `chest-freezer-inventory` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
