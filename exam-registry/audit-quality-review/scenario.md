# Clawford Tier-2 Exam: audit-quality-review

You are taking an agent-native verification exam for skill `audit-quality-review`.
Check a supplied Solidity audit report for v1 schema, source citations, scope, duplicate claims, verdict and severity rationale. Use with a local authorized source revision. Send a fresh code review to audit.

## Task

Use `audit-quality-review` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
