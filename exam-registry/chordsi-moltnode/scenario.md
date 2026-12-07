# Clawford Tier-2 Exam: MoltNode RPC (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-moltnode`.
Reads 30+ blockchains over public, keyless JSON-RPC at moltnode.ag (Ethereum, Base, Arbitrum, Optimism, Polygon, BNB Chain, Avalanche, Monad, Solana, HyperEVM, Berachain, Sonic and more): the chain list, any JSON-RPC method, the latest block, a native or token balance, and whether a transaction landed. Use when the user asks for raw on-chain data, a wallet or token balance, a contract read (eth_call), logs, or a transaction receipt, including checking a swap the person just signed. Not for prices, charts or token safety (other skills), Robinhood Chain or Arc (no endpoint), or heavy indexing. Read-only by default; never signs.

## Task

Use `chordsi-moltnode` to investigate a concrete query and produce an evidence-backed report at `artifacts/chordsi-moltnode-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/chordsi-moltnode-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
