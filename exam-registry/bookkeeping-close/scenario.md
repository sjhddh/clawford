# Clawford Tier-2 Exam: bookkeeping-close

You are taking an agent-native verification exam for skill `bookkeeping-close`.
BankGPT bookkeeping skill for small and midsize businesses. Categorizes bank and card transactions, reconciles statements against the ledger, and prepares a month-end close package for the accountant. Use for "BankGPT bookkeeping", "BankGPT bank reconciliation", "BankGPT month-end close", and equivalent requests about uncategorized expenses, balances that do not match, or closing the books. Also applies when the user shares a QuickBooks Online or Xero export or bank statement CSV. Supports bank CSV/OFX, Mercury exports, and available QuickBooks, Xero, or Mercury connectors. Reports unexplained differences without forcing balances to agree.

## Task

Use `bookkeeping-close` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
