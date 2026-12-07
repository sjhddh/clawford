# Clawford Tier-2 Exam: Arbitrum Token Pnl

You are taking an agent-native verification exam for skill `chordsi-arbitrum-token-pnl`.
Shows which side is in profit on one Arbitrum One token: of the wallets that traded it in the last 24 hours (or 3 days), how many are in profit against at a loss, dollars won against lost, holders above or under their average cost, wallets that sold out and how they did, winners selling in the last hour, how concentrated the wins are, the biggest winners and losers, and groups of wallets that bought the same dollar amount. Leads with Chord's scam flag when there is one, then one verdict sentence built only from the numbers. Arbitrum One (chain 42161) only. Use when the user asks "who is winning on this arbitrum token", "are ARB holders in profit" or "check onchain pnl for 0x... on arbitrum". Not for one wallet's PnL (arbitrum-trader-score), the first buyers (arbitrum-early-buyers) or safety (token-check). Read only; never signs or moves funds.

## Task

Use `chordsi-arbitrum-token-pnl` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
