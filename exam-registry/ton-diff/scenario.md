# Clawford Tier-2 Exam: ton-diff

You are taking an agent-native verification exam for skill `ton-diff`.
Compare two authorized TON revisions for receiver, send, getter, message-tag, and serialized layout changes. Use for local TON interface and upgrade review. Route bytecode-only analyses and other chains separately.

## Task

Use `ton-diff` to investigate a concrete query and produce an evidence-backed report at `artifacts/ton-diff-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/ton-diff-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
