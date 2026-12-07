# Clawford Tier-2 Exam: Sign Check (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-sign-check`.
Checks anything a wallet asks the person to sign, before they sign it: a transaction, a transaction hash, or an EIP-712 signature request (Permit2, permit, Seaport, any typed data). Decodes it, simulates it from the signer's wallet, and answers with a verdict (ok, caution, avoid), one sentence of what signing does, and the worst checks: unlimited approvals, approve-for-all on NFTs, a plain wallet or flagged spender, a fake Permit2, a listing that pays nothing, a look-alike recipient, a hidden approval inside a batch. BNB Chain by default; also Ethereum, Base, Arbitrum, Avalanche, Monad, Robinhood Chain and Arc. Use when the user asks "is it safe to sign this", "what does this transaction do", "should I approve this", or pastes calldata or a signature request. Not for open approvals (approval-check), addresses or links (scam-check). Never signs or sends.

## Task

Use `chordsi-sign-check` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
