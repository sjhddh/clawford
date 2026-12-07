# Clawford Tier-2 Exam: Robinhood Winning Tokens

You are taking an agent-native verification exam for skill `chordsi-robinhood-winning-tokens`.
Where traders made, and lost, the most money on Robinhood Chain in the last 24 hours, from Chord's token PnL board: per token, traders in profit and at a loss, realized dollars, paper gains, volume, and flags for rows that read wrong at a glance (profit a few wallets took, tokens with no last-hour mark whose holders count as 0, paper gains bigger than the day's trading, churn). Says which rows are Robinhood's stock tokens and which only copy a ticker, how much of the day is matched to a wallet, and reads the first flagged winners in detail (who won, holders against their cost). Robinhood Chain (chain 4663) only. Use when the user asks "which Robinhood Chain tokens made traders money today", "where did traders lose on Robinhood Chain" or "what are the winning tokens on Robinhood Chain". Not for one token in full (robinhood-token-pnl), wallets (robinhood-top-traders) or a day summary (robinhood-pulse). Read only; never signs or moves funds.

## Task

Use `chordsi-robinhood-winning-tokens` to investigate a concrete query and produce an evidence-backed report at `artifacts/chordsi-robinhood-winning-tokens-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/chordsi-robinhood-winning-tokens-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
