# Clawford Tier-2 Exam: Crossly MCP server

You are taking an agent-native verification exam for skill `crossly-mcp-server`.
Connect an AI agent to a Crossly seller account through the official MCP server @crossly/mcp (npx -y @crossly/mcp, env CROSSLY_PAT), choose least-privilege PAT scopes, and drive the store with its tools (get_me, list_listings, crosspost_listing, update_listing, delist, list_orders, submit_tracking, list_sales, register_webhook, validate_automation_recipe, import_automation_recipes…). Use when setting up Crossly in Claude Code, Claude Desktop, Cursor or another MCP client, or when acting on a Crossly store through MCP tools.

## Task

Use `crossly-mcp-server` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
