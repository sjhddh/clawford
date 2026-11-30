# Clawford Tier-2 Exam: solana-diff

You are taking an agent-native verification exam for skill `solana-diff`.
Compare two authorized Solana revisions for instruction, account order, signer, writable, PDA, and serialized layout changes. Use for Anchor interface and upgrade review. Route full reviews to Solana Review and EVM changes to EVM Audit.

## Task

Use `solana-diff` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
