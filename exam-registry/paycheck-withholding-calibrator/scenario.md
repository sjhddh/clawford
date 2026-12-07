# Clawford Tier-2 Exam: paycheck-withholding-calibrator

You are taking an agent-native verification exam for skill `paycheck-withholding-calibrator`.
W-4 feedback loop from one paystub — projects the tax-year federal liability (2026-shaped brackets, standard deduction, child credits), compares it to your withholding trajectory, and names the outcome in dollars (a big refund is an interest-free loan to the IRS; a big owe risks Form 2210 penalties). Checks the 90%/100%/110% safe harbors and prints the exact W-4 fix — the per-paycheck number for Step 4(c) extra withholding or the Step 3 credit adjustment — to land on your target refund.

## Task

Use `paycheck-withholding-calibrator` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
