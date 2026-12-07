# Clawford Tier-2 Exam: vike-polymarket-updown

You are taking an agent-native verification exam for skill `vike-polymarket-updown`.
Polymarket's short crypto up/down markets (BTC, ETH, SOL, XRP, DOGE, BNB, HYPE, ZEC over 5 minutes, 15 minutes, an hour, 4 hours or a day) - the exact Chainlink price each window resolves on at its start and its end (the "price to beat"), which side won, and how a whole series resolved over a day or a week, with the slug and time rules that find the market of any window. Use when the user asks "what was the BTC price to beat in the 5-minute market at 14:00" / "did the ETH 15-minute market go up or down" / "how often did Up win on BTC 5m today" / "which Chainlink price did Polymarket use" / "backtest the up/down markets".

## Task

Use `vike-polymarket-updown` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-polymarket-updown-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-polymarket-updown-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
