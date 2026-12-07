# Clawford Tier-2 Exam: vike-perp-liquidations

You are taking an agent-native verification exam for skill `vike-perp-liquidations`.
How much got liquidated on the centralised exchanges, and on which side - forced liquidations of perpetual futures on Binance, Bybit, OKX, Deribit and Aster, one row per liquidation or long and short dollar totals per minute, hour or day, for every coin or one, one venue or all, recorded since 2026-11-30, with how complete each venue's feed is. Use when the user asks "how much got liquidated today" / "were longs or shorts liquidated in the BTC drop" / "biggest ETH liquidations on Bybit in the last hour" / "liquidations per hour since yesterday" / "did shorts get squeezed on Binance".

## Task

Use `vike-perp-liquidations` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-perp-liquidations-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-perp-liquidations-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
