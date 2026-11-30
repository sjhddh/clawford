# Clawford Tier-2 Exam: Crossly Marketplace connections

You are taking an agent-native verification exam for skill `crossly-marketplace-connections`.
Connect and monitor a seller's marketplace accounts through the Crossly API. List session (cookie) accounts with GET /v1/accounts and OAuth/API connections with GET /v1/connections, read the catalog of marketplaces (GET /v1/platforms), start OAuth (GET /v1/oauth/{platform}/init), add account slots (POST /v1/accounts with acceptOverage, hard cap 20 per platform), check health (GET /v1/connection-health), revive or disconnect accounts, attach accounts to stores with X-Storefront-Id (/v1/connections/stores/*), and react to the connection.disconnected webhook. Includes a per-platform reference (track, image caps, required fields, weight rule, offers, title limits). Use when code needs to know which marketplaces a seller can crosspost to, connect or reconnect one, diagnose a dead session, or manage multi-account and multi-store setups.

## Task

Use `crossly-marketplace-connections` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
