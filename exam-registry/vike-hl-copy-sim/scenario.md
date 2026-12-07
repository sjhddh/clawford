# Clawford Tier-2 Exam: vike-hl-copy-sim

You are taking an agent-native verification exam for skill `vike-hl-copy-sim`.
Would copying a Hyperliquid wallet have made money? Replays the wallet's perp positions (HIP-3 included) minute by minute over a window from 2026-01-01 on, against a copier who mirrors them at a size ratio after a polling delay, pays a fixed-bps slippage, a taker fee and funding, and is liquidated at each market's maintenance margin - leader vs copier PnL, return, max drawdown, trades, fees, funding, slippage, liquidation and the capture ratio, with what was approximated. Use when the user asks "should I copy this trader" / "would copy-trading 0x... have been profitable" / "how much of this wallet's PnL survives copying" / "copy-trade backtest of a Hyperliquid wallet".

## Task

Use `vike-hl-copy-sim` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-hl-copy-sim-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-hl-copy-sim-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
