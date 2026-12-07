# Clawford Tier-2 Exam: Send Tokens (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-send-tokens`.
Prepares a transfer of a coin (MON, ETH, AVAX, BNB, USDC on Arc) or an ERC-20 token from the person's wallet to an address on Monad, Robinhood Chain, Arc, Avalanche, Base, BNB Chain, Arbitrum or Ethereum. Resolves the token and its decimals from Chord's lists (never assumes 18), dry-runs the send from the sender's wallet to get the exact network fee, refuses the zero address and a token's own contract, warns when the recipient is a contract, then, after the person's yes, prints the UNSIGNED transaction for their wallet. Use when the user wants to send, transfer, pay or withdraw tokens to an address on one chain. Not for swaps (swap), moving funds between chains (cross-chain), Solana, or NFTs. Never signs, never asks for a key.

## Task

Use `chordsi-send-tokens` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
