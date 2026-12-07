# Clawford Tier-2 Exam: k401-rollover-router

You are taking an agent-native verification exam for skill `k401-rollover-router`.
Old-401(k) decision engine for job changers — leave it, roll to an IRA, roll to the new plan, or convert to Roth. Compounds the fee-drag difference between plan and IRA over your real horizon, prices a Roth conversion at your actual marginal bracket, encodes the indirect-rollover 20%-withholding trap, the 60-day window, the age-55 separator rule vs 59½, and ERISA creditor-protection differences. Ends the "I have three old 401(k)s and no idea" freeze.

## Task

Use `k401-rollover-router` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
