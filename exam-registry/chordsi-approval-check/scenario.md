# Clawford Tier-2 Exam: Approval Check (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-approval-check`.
Lists which contracts can spend a wallet's tokens right now (token allowances and NFT approve-for-all), read on-chain and from GoPlus's index, grouped by risk: revoke now (a plain wallet or a flagged spender), review (unlimited, unknown or young contracts) and contracts Chord knows, with the dollars each can take today. After the person's explicit yes, prints the unsigned revoke calls for their own wallet to sign. BNB Chain by default; also Ethereum, Base, Arbitrum, Avalanche, Monad, Robinhood Chain, Arc, or all at once. Use when the user asks "what have I approved", "revoke my approvals", "is my wallet at risk", "was I drained", or after they signed something odd. Not for a token's safety (token-check), a transaction or signature before signing (sign-check), or an address or link (scam-check). Never signs or sends.

## Task

Use `chordsi-approval-check` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
