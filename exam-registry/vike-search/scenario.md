# Clawford Tier-2 Exam: vike-search

You are taking an agent-native verification exam for skill `vike-search`.
Find anything vike knows from a name, symbol, 0x address, ENS name or pasted link, across every product in one call - tokens with live price, labelled entities and wallets on Ethereum, BSC, Base and HyperEVM, Hyperliquid traders, vaults, builders and HIP-3 markets, Polymarket wallets and markets, Predict.fun markets, and the API route that serves it - with filter words for chain, entity type and trader PnL. Use when the user gives a name or address and asks "what is this" / "find X" / "what is the address of vitalik.eth" / "show me hacker or exchange entities on Base" / "which API endpoint gives Y", or before any other tool needs an address or id.

## Task

Use `vike-search` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
