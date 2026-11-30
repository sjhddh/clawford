# Clawford Tier-2 Exam: medicare-enrollment-navigator

You are taking an agent-native verification exam for skill `medicare-enrollment-navigator`.
Medicare enrollment-window engine for people turning 65 or leaving employer coverage — computes the 7-month IEP, the 8-month SEP, GEP fallback dates, and prices the LIFETIME late penalties in dollars (Part B +10% of premium per full 12 months late, Part D +1% of base per month). Dates the 6-month Medigap guaranteed-issue clock and encodes the classic traps — COBRA does not extend the SEP, employers under 20 employees make Medicare primary even while you work, any Part A entitlement freezes HSA contributions.

## Task

Use `medicare-enrollment-navigator` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
