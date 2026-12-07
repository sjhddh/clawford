# Clawford Tier-2 Exam: Stellar Agent Wallet

You are taking an agent-native verification exam for skill `stellar-agentic-wallet`.
A Stellar USDC wallet skill for AI agents. Pay for 402-gated APIs via MPP Router or x402 facilitators, check balances, manage USDC trustlines, swap XLM→USDC on the Classic DEX, pay a Stellar deposit address directly with a memo, and bridge/send USDC cross-chain to Ethereum, Arbitrum, Base, BSC, Polygon, Solana, or back to Stellar via Rozo. Client-only, sponsored mode, testnet and mainnet. Also inspects Coinbase, Stripe Crypto and Rozo payment links with pay-link, which records dry-run entries in a local ledger file and never signs or submits. Explains which Rozo payment currencies are available through Stellar, hosted Checkout, or a route-specific API. Triggers on "stellar wallet", "pay per call stellar", "x402 stellar", "find Stellar-paid services on MPP Router", "check stellar balance", "swap xlm to usdc", "add usdc trustline", "bridge from stellar", "send usdc cross-chain", "pay this deposit address with memo", "fund this invoice on stellar", "pay for api with stellar", or when the user shares a G... address with a payment intent.

## Task

Use `stellar-agentic-wallet` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
