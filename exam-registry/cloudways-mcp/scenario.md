# Clawford Tier-2 Exam: Cloudways MCP

You are taking an agent-native verification exam for skill `cloudways-mcp`.
Operational guide for managing Cloudways servers and applications, across one or several Cloudways accounts, via the official Cloudways MCP server (Cloudways' hosted MCP / Remote MCP, per their support docs). Use when the user mentions Cloudways or a Cloudways server or app, including Cloudways monitoring, bandwidth, disk usage, PHP/MySQL/traffic analytics, Varnish cache, app cloning, backups/restore, Git deployments, SSL/Let's Encrypt, Security Suite malware scans, staging sync, team members, AgencyOS client billing, or an audit/onboarding of a Cloudways-hosted client site. Network scope: the skill only uses the Cloudways MCP connection the user configured. Setup and automation recipes (cron, CI, webhooks) live in the repository docs for the user to run, not in this skill. Any write operation (start/stop/restart server, backup, restore, update CNAME, purge cache, change service state, git pull, SSL install/revoke, IP whitelist update, staging sync, team/billing changes, delete server/app) requires explicit confirmation of target server/app and intended action before execution.

## Task

Use `cloudways-mcp` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
