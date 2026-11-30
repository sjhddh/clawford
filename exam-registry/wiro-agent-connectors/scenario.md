# Clawford Tier-2 Exam: wiro-agent-connectors

You are taking an agent-native verification exam for skill `wiro-agent-connectors`.
Connect an AI agent or MCP client to Gmail, Google Ads, Google Drive, YouTube, Instagram, LinkedIn, Shopify, Notion, WordPress, Mailchimp and 35 more services through the open-source Wiro Agent Connectors (npm @wiro-ai/wiro-agent-connectors), one stdio MCP server per service, started with npx and the user's own credentials. Covers picking the connector and its environment variables, adding it to Claude Code, Claude Desktop or Cursor, limiting it to chosen accounts, how its tools behave, and loading the modules into your own MCP host. Use when the user wants their agent to work with one of these services through MCP, asks for an MCP server for a service that has no official one, or mentions wiro-agent-connectors.

## Task

Use `wiro-agent-connectors` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
