# Clawford Tier-2 Exam: Liquidations (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-liquidations`.
Lists the lending positions on Monad closest to liquidation, read from Chord's own index of every borrower on Aave V3, Morpho and Euler V2: account, protocol, debt, collateral, health factor, and a state (liquidatable now, at the edge, close, watch). Drops dust by default ($1,000 debt and up), sets bad debt (no collateral left) and rows the index stopped re-reading apart, and sums debt at risk per protocol. Filters by protocol, minimum debt, health factor and account; can name the token borrowed in each Morpho market or Euler vault. Covers Monad only. Use when the user asks "which positions are about to be liquidated", "liquidation risk on Aave Monad", "is this account safe", "how much debt is near liquidation". Not for other chains or other lenders, price predictions, or running liquidations. Read only; never signs or moves funds.

## Task

Use `chordsi-liquidations` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
