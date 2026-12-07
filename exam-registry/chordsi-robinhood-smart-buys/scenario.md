# Clawford Tier-2 Exam: Robinhood Smart Buys

You are taking an agent-native verification exam for skill `chordsi-robinhood-smart-buys`.
What Robinhood Chain's 100 most profitable wallets of the last 24 hours bought and sold in the last 12 hours (or 4, or 1): the tokens they net bought and net sold, how many of them, net dollars, the biggest buyers and sellers with their board rank, Chord's scam screen of each token and whether it is Robinhood's stock token; for the three most bought, known red flags found or none found. Says how much of the window is matched to a wallet yet (Robinhood Chain matches swaps to wallets a few hours late, so short windows are thin). Wallets ranked by realized profit with bots and screened tokens left out; WETH and stablecoins left out. Robinhood Chain (chain 4663) only. Use when the user asks "what are the top Robinhood Chain traders buying" or "smart money buys on Robinhood Chain today". Not for who the wallets are (robinhood-top-traders), one wallet (robinhood-trader-score) or other chains (bsc-smart-buys, smart-money). Shows what they did, not what to do; read only.

## Task

Use `chordsi-robinhood-smart-buys` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
