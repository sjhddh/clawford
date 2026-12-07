# Clawford Tier-2 Exam: x402lint

You are taking an agent-native verification exam for skill `x402lint`.
Conformance scanner and graded discovery directory for x402 sellers. Lint an origin against 25 checks covering the protocol surface, agent docs, and directory standing (x402scan / Bazaar), and get an A–F grade with per-check evidence and a one-line fix for each finding. Cached full reports are free, free re-checks verify your fixes, and an embeddable live grade badge is available. A paid $0.05 scan forces a fresh run. The graded directory is free to browse, with a paid machine tier (full export + change feed). A grade measures protocol conformance only and is NOT an endorsement. Pay-per-call via x402 (USDC on Base); no accounts, no keys.

## Task

Use `x402lint` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
