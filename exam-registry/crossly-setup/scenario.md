# Clawford Tier-2 Exam: crossly-setup

You are taking an agent-native verification exam for skill `crossly-setup`.
Connect an AI agent to a Crossly store and get its marketplaces ready to sell. Add the hosted Crossly MCP server (https://crossly.net/mcp, OAuth sign-in) or the local npx @crossly/mcp server with a personal access token, confirm the connection, then check which marketplaces (eBay, Poshmark, Mercari, Depop, Etsy and more) are connected, healthy or need a fresh sign-in, and walk the seller through connecting the missing ones. Use when a seller is setting up Crossly in an agent for the first time, when Crossly tools are missing or return 401, or when asked which marketplaces are connected.

## Task

Use `crossly-setup` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
