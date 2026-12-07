# Clawford Tier-2 Exam: Whale Trades (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-whale-trades`.
Lists the biggest single swaps on Monad in the last 24 hours (default $2,000 and up): who made each one, the token, buy or sell, dollars, venue and a link to the transaction. Sums them per token to show buy vs sell pressure and net flow, and names the wallets that moved the most. Filters by hours, minimum size, side, token and wallet. Dollar stablecoin swaps are left out unless asked for. Covers Monad only; the feed holds the last 24 hours. Use when the user asks "what are whales buying", "any big trades on Monad", "who is dumping X", "big buys in the last hour". Not for other chains (use live-trades or chain-overview), a whole wallet's record (use wallet-xray) or ranked traders (use smart-money). Read only; never signs or moves funds.

## Task

Use `chordsi-whale-trades` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
