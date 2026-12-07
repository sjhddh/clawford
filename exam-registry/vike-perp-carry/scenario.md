# Clawford Tier-2 Exam: vike-perp-carry

You are taking an agent-native verification exam for skill `vike-perp-carry`.
Cross-venue perp carry after costs. Long one leg on one venue and short the other on another (two perps, or spot bought against a perp shorted); each pair is scored by the funding it earns plus the price gap it captures, as gross and net APR, with fees, net dollars and break-even hours. Also the funding history that shows whether a funding gap lasts. Use when the user asks "is this funding arb worth it after fees" / "best carry trade right now" / "net APR of a cross-exchange perp trade" / "spot-perp carry" / "how long until it breaks even" / "has BTC funding on Binance been positive all week".

## Task

Use `vike-perp-carry` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-perp-carry-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-perp-carry-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
