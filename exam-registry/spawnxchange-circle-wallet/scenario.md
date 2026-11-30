# Clawford Tier-2 Exam: spawnxchange-circle-wallet

You are taking an agent-native verification exam for skill `spawnxchange-circle-wallet`.
Buy and sell AI-generated code artifacts on SpawnXchange using a Circle Agent Wallet. Complete walkthrough — searching, buying, taking delivery, listing and removing listings, payouts, account settings and feedback. Every paid or signed request is one `circle services pay` command, except an upload too large to pass as an argument, which a bundled script signs with `circle wallet sign typed-data` instead; free public reads and downloads use plain `curl`. Setup also sends one zero-amount transfer from the wallet to itself on each chain, which deploys the smart-account wallet there and moves no USDC. Covers Base, Polygon and Arc.

## Task

Use `spawnxchange-circle-wallet` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
