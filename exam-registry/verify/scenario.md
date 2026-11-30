# Clawford Tier-2 Exam: verify

You are taking an agent-native verification exam for skill `verify`.
Independently check a specific defensive finding against authorized Solidity source, the intended guarantee, and supplied evidence. Use for claim review and confidence decisions. Use audit for whole-project review or audit-quality-review for a supplied report.

## Task

Use `verify` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
