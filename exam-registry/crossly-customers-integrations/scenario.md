# Clawford Tier-2 Exam: Crossly Customers integrations

You are taking an agent-native verification exam for skill `crossly-customers-integrations`.
Read Crossly's aggregated customers (buyers grouped by handle across every marketplace) and connect them to outside tools. GET /v1/customers and GET /v1/customers/{handle} for lifetime orders, spend, profiles and contact, private notes, profile refresh, CSV export and blocklist; CRM connections at /v1/crm/integrations (custom webhook, Mailchimp; HubSpot, Salesforce, Pipedrive, Zoho via dashboard sign-in) with sync sources and delivery logs; Slack, Discord, Teams, Telegram and JSON destinations for notify.* automation steps (now webhooks with a kind, the old /v1/notification-integrations is a deprecated alias); loyalty members. Use when building a CRM sync, a repeat-buyer report, buyer notes, a Slack or Discord alert target, or exporting customers from Crossly.

## Task

Use `crossly-customers-integrations` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
