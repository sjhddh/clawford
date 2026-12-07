# Clawford Tier-2 Exam: Backtest (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-backtest`.
Backtests a rule-based trading strategy on Chord's stored candles: supertrend, EMA cross, RSI mean reversion, Donchian breakout or buy and hold, long, short or both, with optional stop-loss, take-profit, leverage and fee. Covers any Hyperliquid perp (BTC, ETH, SOL, HYPE, kPEPE...) and FX and metals from Dukascopy (EURUSD, USDJPY, gold, silver and more), on 1m to 1d bars. Returns total return, CAGR, max drawdown, Sharpe, win rate, profit factor and exposure next to buy and hold, the assumptions, a trade summary or every trade, and the equity curve as CSV. Use when the user asks to backtest or test a strategy or indicator, how supertrend or an EMA cross did on a coin or a currency, or to compare a rule with holding. Not for stocks or on-chain tokens without a perp, live signals, or advice on what to trade. Read only; never trades.

## Task

Use `chordsi-backtest` to investigate a concrete query and produce an evidence-backed report at `artifacts/chordsi-backtest-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/chordsi-backtest-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
