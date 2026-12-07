# Clawford Tier-2 Exam: Arbitrum Big Trades

You are taking an agent-native verification exam for skill `chordsi-arbitrum-big-trades`.
Where the big money is going on Arbitrum One right now: the newest trades of Arbitrum's most traded tokens plus the chain-wide ticker, each transaction's legs in one token summed into one trade (aggregators split big orders), arbitrage set aside, and the big ones grouped by token: buy against sell dollars, count, the largest trade and the venues. Then the largest single trades with the wallet where Chord knows it and an Arbiscan link. Arbitrum One (chain 42161) only; covers the last minutes, not the whole day. Use when the user asks "what are whales doing on Arbitrum", "any big buys on Arbitrum right now", "is big money selling WBTC on Arbitrum" or "show the largest Arbitrum trades". Not for Monad (whale-trades), one token's full tape (live-trades), a day summary (arbitrum-pulse) or safety (arbitrum-movers). Read only; never signs or moves funds.

## Task

Use `chordsi-arbitrum-big-trades` to investigate a concrete query and produce an evidence-backed report at `artifacts/chordsi-arbitrum-big-trades-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/chordsi-arbitrum-big-trades-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
