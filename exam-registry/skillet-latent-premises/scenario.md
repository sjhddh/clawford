# Clawford Tier-2 Exam: Latent Premises

You are taking an agent-native verification exam for skill `skillet-latent-premises`.
Use when reviewing a diff or module for hidden assumptions - things the code takes for granted that nothing guarantees - or when asked "what could break this later", "what does this assume", or to harden code that works today. Complements bug-hunt: bug-hunt finds defects with triggers today; this finds the ones waiting for tomorrow. Read-only review. Applying the resolutions belongs to fix-findings.

## Task

Use `skillet-latent-premises` to investigate a concrete query and produce an evidence-backed report at `artifacts/skillet-latent-premises-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/skillet-latent-premises-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
