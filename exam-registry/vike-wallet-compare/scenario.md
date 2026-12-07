# Clawford Tier-2 Exam: vike-wallet-compare

You are taking an agent-native verification exam for skill `vike-wallet-compare`.
Diff two wallets — find their shared counterparties (both transacted with these addresses) and shared tokens (both touched these tokens) within a window. Use when the user asks "are these two wallets related" / "what do X and Y have in common" / "find connections between wallet A and B".

## Task

Use `vike-wallet-compare` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-wallet-compare-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-wallet-compare-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
