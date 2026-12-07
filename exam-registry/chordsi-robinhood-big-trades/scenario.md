# Clawford Tier-2 Exam: Robinhood Big Trades

You are taking an agent-native verification exam for skill `chordsi-robinhood-big-trades`.
Where the big money is going on Robinhood Chain right now: the newest trades of the chain's most traded tokens (WETH, Robinhood's stock tokens such as NVDA, the busiest memes), each transaction's legs in one token summed into one trade (aggregators split big orders), arbitrage set aside, and the big ones grouped by token: buy against sell dollars, count, the largest trade and the venues. Then the largest single trades with a Blockscout link and the wallet once Chord has matched one. Robinhood Chain (chain 4663) only; covers the last minutes, not the whole day. Use when the user asks "what are whales doing on Robinhood Chain", "any big buys of stock tokens right now", "is big money selling NVDA on Robinhood Chain" or "show the largest Robinhood Chain trades". Not for Monad (whale-trades), one token's full tape (live-trades), a day summary (robinhood-pulse) or safety (robinhood-movers). Read only; never signs or moves funds.

## Task

Use `chordsi-robinhood-big-trades` to investigate a concrete query and produce an evidence-backed report at `artifacts/chordsi-robinhood-big-trades-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/chordsi-robinhood-big-trades-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
