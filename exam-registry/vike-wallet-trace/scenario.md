# Clawford Tier-2 Exam: vike-wallet-trace

You are taking an agent-native verification exam for skill `vike-wallet-trace`.
Counterparty graph traversal from a root wallet outward. At each hop, expand to the top N counterparties by USD volume; edges carry the direction of the flow. Use when the user asks for "the counterparty graph of X" / "trace 3 hops around this wallet" / "show the network around X" / "who is connected to this wallet within N hops".

## Task

Use `vike-wallet-trace` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-wallet-trace-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-wallet-trace-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
