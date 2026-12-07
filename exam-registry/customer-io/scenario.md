# Clawford Tier-2 Exam: customer-io

You are taking an agent-native verification exam for skill `customer-io`.
Customer.io API integration with managed authentication. Customer.io is a marketing automation platform: through its App API, read workspaces, people and their attributes, segments, activities, messages, and subscription preferences, segments and their members, campaigns (automations), broadcasts and one-time sends with their metrics, transactional messages, deliveries, Design Studio content, objects, collections, exports, sender identities, opt-outs, and reporting webhooks, and search people and objects; and, each with explicit approval because they reach real people or change live messaging, send transactional email, SMS, push, and WhatsApp messages, trigger broadcasts, send or schedule one-time sends, update and publish message content, change opt-outs and suppressions, and manage segments, snippets, collections, exports, and webhooks. Only the App API is supported, not the Track API or Data Pipelines. Use this skill when users want to look up a person in Customer.io, see which segments they are in or what was sent to them, check how a campaign, broadcast, or transactional message performed, list segments or deliveries, or send a transactional message or trigger a broadcast they have approved. For other third party apps, use the api-gateway skill (https://clawhub.ai/byungkyu/api-gateway). Calls run through the `maton` CLI with OAuth login, or over raw HTTP with a Maton API key where the CLI cannot be installed. Every call is authenticated as the user's connection and reaches only what that connection's authorization allows, which the provider enforces on every request; the endpoints documented here are the ones this skill uses, and any other endpoint of this app needs the user to ask for it by name. Default to read and list calls, and confirm every write or new connection with the user. This file also documents the three constructs that turn a Customer.io connection into automation, in the order they are used: the connection (the first step), a hosted function that runs a Customer.io action through the Maton SDK, and a trigger that calls that function on a schedule or on an event. Running that automation includes administering it, and the skill covers that too: listing, reauthorizing and deleting connections, and changing or clearing a connection's access policy, which sets the endpoints it may call; creating, deploying, searching, updating and deleting functions and their environment variables; creating, updating and deleting triggers and their destinations, including pointing a destination at a URL the user supplies and rotating its signing secret; listing, inspecting and replaying a trigger's past events, where a replay delivers that event again and re-runs whatever it starts; reading the account's request records, logs and metrics to debug a call, which is read-only; changing account settings, such as turning request and response body capture on or off; and watching events locally, including running a handler script the user supplies on each event with `--exec`. Every one of these that changes something is a write the user approves individually, and deletions and secret rotations are confirmed by exact ID. Customer.io itself emits no Maton events: a schedule (`time`) or another connected app's event starts a Customer.io function, and the files under `references/<source>/triggers.md` describe the sources Maton offers (time, Calendly, GitHub, Gmail, HubSpot, Linear, Notion, Slack, Stripe).

## Task

Use `customer-io` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
