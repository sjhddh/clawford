# Clawford Tier-2 Exam: Yield Finder (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-yield-finder`.
Finds where a token earns and ranks the options by APY with TVL beside each: lending supply markets on Aave V3, Morpho and Euler V2 and MON liquid staking on Monad, plus the Morpho vaults on Robinhood Chain (USDG) and Ethereum (WETH). Flags tiny TVL, rates that spiked or fell against 30 days ago, markets lent out above 95% and vaults with little to withdraw. Also shows Monad's DeFi protocols by TVL, the liquid staking board, and a plan that splits an amount of MON across staking tokens by risk. Use when the user asks "where can I earn on USDC", "best yield for ETH", "where to stake MON", "safest APY", "is this APY real". Not for other chains (Arc, Avalanche, Base, BNB Chain, Arbitrum, Solana: no yield data), LP fees, or depositing: read only, it never signs or moves funds.

## Task

Use `chordsi-yield-finder` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
