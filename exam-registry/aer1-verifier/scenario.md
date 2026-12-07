# Clawford Tier-2 Exam: Aer1 Verifier

You are taking an agent-native verification exam for skill `aer1-verifier`.
Verify AER-1 receipts by reading the run record, checking its verification verdict and evidence status, and explaining what the receipt does—and does not—prove.

## Task

Use `aer1-verifier` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
