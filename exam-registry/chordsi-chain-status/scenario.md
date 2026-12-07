# Clawford Tier-2 Exam: Chain Status (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-chain-status`.
Says whether Chord's data is fresh on each chain right now: quotes (the routing engine plus a test quote sent every minute), the trade tape (age of the newest indexed trade) and, for one chain, the hourly rollups behind boards and charts, each fresh, lagging or down with the lag in seconds, blocks or slots. Adds uptime over 24 hours to 90 days, bad minutes, open and recent incidents, and which features each chain serves. Covers Monad, Robinhood Chain, Arc, Avalanche, Base, BNB Chain, Arbitrum, Ethereum and Solana. Use before trusting another answer ("is Solana data up to date", "why is the Base board empty", "is Chord down"), or when the user asks about uptime or incidents. Not for a chain's trading activity (use chain-overview) or blockchain health itself. Free; read only.

## Task

Use `chordsi-chain-status` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
