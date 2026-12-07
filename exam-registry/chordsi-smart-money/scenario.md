# Clawford Tier-2 Exam: Smart Money (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-smart-money`.
Ranks the wallets that keep making money on a chain, from Chord's own trade tape, by a score that adjusts profit for skill and luck: routers, bots, snipers, scalpers and one operator's extra wallets are removed first, and the answer says how many. Each wallet comes with profit, realized and open, volume, win rate, style and its best token. Optional: read the newest swaps of the top wallets and sum what they are buying. Covers Monad, Robinhood Chain, Arc and Solana. Use when the user asks "who are the best traders on X", "what is smart money buying", "wallets to follow", "top traders this week". Not for one wallet's full record (use wallet-xray) or a token's holders (use holders). Read only; never signs or moves funds.

## Task

Use `chordsi-smart-money` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
