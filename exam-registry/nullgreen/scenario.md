# Clawford Tier-2 Exam: NullGreen

You are taking an agent-native verification exam for skill `nullgreen`.
Publish gate that reports a rejection rate instead of a pass rate. Deterministic exact-match verifier (no LLM judge), locked-protocol task registry, mutation matrix with oracle positive controls, per-family negative controls for code and answer tasks, a coverage meta-audit that lists every skipped file and every read failure, and semantic contamination probes with reversal arms. Use when publishing or reviewing an AI skill, before trusting a green check, or when a gate feels too easy to pass. Not a runtime guardrail; it grades the harness, not an agent's live tool calls.

## Task

Use `nullgreen` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
