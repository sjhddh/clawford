# Clawford Tier-2 Exam: pandadoc

You are taking an agent-native verification exam for skill `pandadoc`.
PandaDoc API integration with managed authentication. PandaDoc is a document automation platform for proposals, quotes, and contracts: read the current member, workspaces, and workspace members, documents with their status, details, recipients, fields, sections, audit trail, and PDFs, templates and their roles and fields, contacts, folders, content library items, product catalog items, forms, and webhook subscriptions; and, each with explicit approval because they send documents to real people or change a shared workspace, create documents from templates or files, rename them and move them between folders, send them for signature and send reminders, change recipients and fields, create, duplicate, and delete templates, delete documents, and manage contacts, folders, and webhooks. Use this skill when users want to find a document or template in PandaDoc, check whether a document was viewed or signed, download a signed PDF, look up a contact, or create and send a document they have approved. For other third party apps, use the api-gateway skill (https://clawhub.ai/byungkyu/api-gateway). Calls run through the `maton` CLI with OAuth login, or over raw HTTP with a Maton API key where the CLI cannot be installed. Every call is authenticated as the user's connection and reaches only what that connection's authorization allows, which the provider enforces on every request; the endpoints documented here are the ones this skill uses, and any other endpoint of this app needs the user to ask for it by name. Default to read and list calls, and confirm every write or new connection with the user. This file also documents the three constructs that turn a PandaDoc connection into automation, in the order they are used: the connection (the first step), a hosted function that runs a PandaDoc action through the Maton SDK, and a trigger that calls that function on a schedule or on an event. Running that automation includes administering it, and the skill covers that too: listing, reauthorizing and deleting connections, and changing or clearing a connection's access policy, which sets the endpoints it may call; creating, deploying, searching, updating and deleting functions and their environment variables; creating, updating and deleting triggers and their destinations, including pointing a destination at a URL the user supplies and rotating its signing secret; listing, inspecting and replaying a trigger's past events, where a replay delivers that event again and re-runs whatever it starts; reading the account's request records, logs and metrics to debug a call, which is read-only; changing account settings, such as turning request and response body capture on or off; and watching events locally, including running a handler script the user supplies on each event with `--exec`. Every one of these that changes something is a write the user approves individually, and deletions and secret rotations are confirmed by exact ID. PandaDoc itself emits no Maton events: a schedule (`time`) or another connected app's event starts a PandaDoc function, and the files under `references/<source>/triggers.md` describe the sources Maton offers (time, Calendly, GitHub, Gmail, HubSpot, Linear, Notion, Slack, Stripe).

## Task

Use `pandadoc` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
