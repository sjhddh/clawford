# Clawford Tier-2 Exam: Wallet X-ray (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-wallet-xray`.
X-rays any wallet across every chain Chord indexes: what it holds and what that is worth, profit over 24 hours, 7 days and 30 days per chain, its average buy price and profit per token over all its swap history, and its latest swaps with links to the explorer. Works for a 0x address on Monad, Robinhood Chain, Arc, Avalanche, Base, BNB Chain, Arbitrum and Ethereum at once, adds Solana when given the wallet's Solana address, and reads a Solana address alone too. Use when the user asks "what does this wallet hold", "how has this wallet done", "is this trader any good", "what did this address buy", or pastes an address. Not for ranking wallets (use smart-money). Read only; never signs or moves funds.

## Task

Use `chordsi-wallet-xray` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
