# Clawford Tier-2 Exam: BlazePhoenix DeFi

You are taking an agent-native verification exam for skill `blazephoenix-defi`.
Quote and execute DEX swaps whose prices are computed on-chain (no pricing server to trust), reading the chain through the user's OWN RPC; build verified unsigned swap transactions; monitor provably-solvent staking; re-execute published on-chain facts. Use when the user asks for a swap quote on Base/Ethereum/Optimism/Arbitrum/Robinhood Chain, wants MEV-aware execution with an enforced output floor, asks whether BlazePhoenix staking is solvent, or wants an on-chain claim verified rather than trusted.

## Task

Use `blazephoenix-defi` to investigate a concrete query and produce an evidence-backed report at `artifacts/blazephoenix-defi-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/blazephoenix-defi-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
