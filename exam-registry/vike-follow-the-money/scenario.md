# Clawford Tier-2 Exam: vike-follow-the-money

You are taking an agent-native verification exam for skill `vike-follow-the-money`.
Trace where the money of one wallet went - the outbound graph hop by hop, the actual transfers, every node labelled, stopping at an exchange - then watch the trail live. Use when the user asks "where did the funds from 0x... go" / "follow the money" / "trace this exploit or scam wallet" / "did it reach an exchange" / "investigate this address".

## Task

Use `vike-follow-the-money` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-follow-the-money-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-follow-the-money-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
