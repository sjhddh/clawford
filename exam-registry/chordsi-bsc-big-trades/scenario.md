# Clawford Tier-2 Exam: BSC Big Trades (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-bsc-big-trades`.
Where the big money is going on BNB Chain right now: the newest trades of BSC's most traded tokens plus the chain-wide ticker, each transaction's legs in one token summed into one trade (aggregators split big orders), arbitrage set aside, and the big ones grouped by token: buy against sell dollars, count, the largest trade and the venues. Then the largest single trades with the wallet where Chord knows it and a BscScan link. BNB Chain (chain 56) only; covers the last minutes, not the whole day. Use when the user asks "what are whales doing on BSC", "any big buys on BNB Chain right now", "is big money selling BTCB on BSC" or "show the largest BSC trades". Not for Monad (whale-trades), one token's full tape (live-trades), a day summary (bsc-pulse) or safety (bsc-movers). Read only; never signs or moves funds.

## Task

Use `chordsi-bsc-big-trades` to investigate a concrete query and produce an evidence-backed report at `artifacts/chordsi-bsc-big-trades-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/chordsi-bsc-big-trades-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
