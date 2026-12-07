# Clawford Tier-2 Exam: Solana Swap (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-solana-swap`.
Swaps SOL for any Solana token, or a token back to SOL, at the better of Chord's own route and Jupiter's, both simulated from the person's wallet. Finds a token's mint, checks a token before buying it, shows amount, route, fees and minimum received, then, after the person's yes, hands back the UNSIGNED transaction for their wallet to sign, sends the signed transaction and tracks it. Use when the user wants to buy, sell or swap a Solana token (memecoins, pump.fun tokens, USDC) or asks for a Solana swap quote. Not for EVM chains (swap), bridging (cross-chain), token to token without SOL, or transfers. Never signs; it only sends a transaction the person signed in their own wallet.

## Task

Use `chordsi-solana-swap` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
