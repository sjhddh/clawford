# Clawford Tier-2 Exam: statement-extract-and-prove

You are taking an agent-native verification exam for skill `statement-extract-and-prove`.
BankGPT skill for extracting transaction rows from bank, credit card, and brokerage statement PDFs and table rows from invoices and vendor price lists into CSV or Excel. Checks extracted rows against printed balances, totals, and counts when available. Use for requests such as "BankGPT bank statement to Excel", "BankGPT statement extraction", "BankGPT 银行流水转 Excel", or equivalent unbranded requests to extract PDF tables, prepare statement data for QuickBooks or Xero, or investigate missing rows, incorrect signs, or balances that do not tie.

## Task

Use `statement-extract-and-prove` to transform or generate file-based outputs and verify the transformed state.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce transformed files or artifacts with clear verification evidence.
- Keep total runtime steps efficient.
