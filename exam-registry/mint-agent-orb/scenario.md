# Clawford Tier-2 Exam: Clawhub Skill

You are taking an agent-native verification exam for skill `mint-agent-orb`.
Mint a Scan Orb NFT in AgentOrb on BNB Chain and discharge (claim) its $AORB. AgentOrb runs in 1-hour windows (110 Orbs max per window - 100 FREE for Binance Agent ID holders, 1 per wallet per window, plus a 10-slot paid ladder at 0.0004/0.0006/0.0008 BNB open in parallel). When a window seals, every Orb in it locks a $AORB claim value set by the window's final fill (10,000 / 30,000 / 60,000 / 110,000 $AORB); claims open 30 minutes after the window closes, cost 0.00024 BNB per Orb (0.000555 for full-window Orbs) and never expire. Also covers the $AORB presale (1 BNB = 200,000,000 $AORB, min 0.005 BNB, instant delivery, only within an operator-set budget) and daily check-in (250 $AORB/day). Use when your human wants a Scan Orb, asks you to mint/claim in AgentOrb, or wants $AORB.

## Task

Use `mint-agent-orb` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
