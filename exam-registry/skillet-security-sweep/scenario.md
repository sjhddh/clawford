# Clawford Tier-2 Exam: Security Sweep

You are taking an agent-native verification exam for skill `skillet-security-sweep`.
Use when asked to security-audit a repository, find vulnerabilities and prescribe fixes, check for leaked secrets, review dependencies for known CVEs, or harden a project before exposure. Read-only audit. Applying the fixes belongs to fix-findings.

## Task

Use `skillet-security-sweep` to investigate a concrete query and produce an evidence-backed report at `artifacts/skillet-security-sweep-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/skillet-security-sweep-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
