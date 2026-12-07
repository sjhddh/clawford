# Clawford Tier-2 Exam: Crossly CLI

You are taking an agent-native verification exam for skill `crossly-cli`.
Drive Crossly from the terminal and from scripts or agents with @crossly/cli (bin crossly, 0.3.0). Install, sign in (crossly login with browser PKCE loopback, --device code flow; CROSSLY_PAT takes precedence over ~/.crossly/auth.json), run any of the 2,917 generated commands (crossly GROUP VERB, or crossly api TOOL with the MCP registry names, crossly api --list --json for schemas), the hand-written workflows (listings publish --to, orders ship --yes, inventory import/export, logs -f, dev --forward, mcp install), the --json/--ndjson/--dry-run/--idempotency-key flags, exit codes 0/1/2/4/5, and CROSSLY_API_BASE_URL for the sandbox; plus the shopper CLI crossly-buyer (@crossly/buyer-cli, CROSSLY_BUYER_TOKEN). Use when scripting Crossly in shell or CI, wiring the CLI into an agent, forwarding webhooks to localhost, or decoding a crossly exit code.

## Task

Use `crossly-cli` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
