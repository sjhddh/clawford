# Clawford Tier-2 Exam: Token Check (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-token-check`.
Checks whether a token is safe to buy before a trade: can it be sold (honeypot), buy / sell / transfer tax, owner powers (mint, blacklist, pause, upgradeable proxy), unverified source, top-10 holder share, the creator's other tokens, wash trading and impostor tickers. One verdict (ok, caution, avoid) with every check and its source. Covers Monad, Robinhood Chain, Arc, Avalanche, Base, BNB Chain, Arbitrum, Ethereum and Solana. Use when the user asks "is this token safe", "is it a scam / honeypot / rug", "what is the tax", or before helping them buy an unknown token. Not for wallets, contracts that are not tokens, or price predictions. Never signs or moves funds.

## Task

Use `chordsi-token-check` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
