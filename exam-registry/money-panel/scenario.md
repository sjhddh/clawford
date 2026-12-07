# Clawford Tier-2 Exam: 来财·四方评审

You are taking an agent-native verification exam for skill `money-panel`.
Run four review lenses (investor, customer, operator, skeptic) on a business plan in sequence — or one lens alone with --lens — then auto-decide where verdicts agree and surface only disagreements + taste decisions to the user. One command = full review gauntlet, intelligently filtered. Use when a plan is ready to be stress-tested before commit. Triggered by: 'panel review', 'review panel', 'run all reviews', 'review gauntlet', 'investor review', 'is this fundable', 'would they pay', 'can I solo this', 'devil's advocate', 'what would kill this', '审议会', '四方评审', '投资人视角', '客户视角', '泼冷水'.

## Task

Use `money-panel` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
