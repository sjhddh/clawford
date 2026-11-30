# Clawford Tier-2 Exam: lowdown-mcp-lookup

You are taking an agent-native verification exam for skill `lowdown-mcp-lookup`.
Before installing or connecting to an MCP server, look up what Lowdown has recorded about it - the official MCP Registry declaration and its recent changes, the npm and PyPI status of the packages it declares (latest version, deprecated, yanked, 404), plus observed reachability, HTTP status, tool names, tool-schema changes and payment terms stated in HTTP 402 answers - through a public read-only API with no key.

## Task

Use `lowdown-mcp-lookup` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
