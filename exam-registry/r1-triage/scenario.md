# Clawford Tier-2 Exam: Rabbit R1 Triage

You are taking an agent-native verification exam for skill `r1-triage`.
Diagnose why a Rabbit R1 cannot reach its OpenClaw gateway. Use whenever the operator says the R1 is stuck, spinning, "thinking" forever, "listening…" with no transcript, "no active openclaw sessions", "resuming…" that never ends, "not responding", "unable to connect", or asks to check the rabbit. Runs a read-only triage script and interprets the verdict: server-side fault vs Rabbit cloud/device fault, with the specific next action. An optional live probe (off by default, only with the operator's OK) sends one test prompt.

## Task

Use `r1-triage` to investigate a concrete query and produce an evidence-backed report at `artifacts/r1-triage-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/r1-triage-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
