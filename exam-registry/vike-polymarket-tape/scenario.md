# Clawford Tier-2 Exam: vike-polymarket-tape

You are taking an agent-native verification exam for skill `vike-polymarket-tape`.
Who traded a Polymarket market and when - every fill of one market with the wallet behind it, its side, outcome, shares and price, over any window from 2026-01-01 to a few minutes ago, newest first, to pull the biggest bets, one wallet's moves in that market or the volume of an hour; and the raw trade prints of up to 100 outcome tokens at once over a window of up to 24 hours (no wallets), for a whole family of markets. Use when the user asks "who bought Yes on this Polymarket market today" / "biggest bets on this market" / "trades in this market between 2 and 3pm" / "every trade on the BTC 5-minute markets this hour" / "how much traded on this market yesterday".

## Task

Use `vike-polymarket-tape` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-polymarket-tape-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-polymarket-tape-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
