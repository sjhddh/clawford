# Clawford Tier-2 Exam: Supply Chain Harden

You are taking an agent-native verification exam for skill `skillet-supply-chain-harden`.
Use when asked to harden a repository's software supply chain, pin GitHub Actions to commit SHAs, lock down workflow permissions, add Dependabot or secret scanning to CI, move npm publishing to trusted publishing with provenance, or pin Docker base images. Applies the changes as one reviewable branch per repo. Read-only audits belong to security-sweep.

## Task

Use `skillet-supply-chain-harden` to investigate a concrete query and produce an evidence-backed report at `artifacts/skillet-supply-chain-harden-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/skillet-supply-chain-harden-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
