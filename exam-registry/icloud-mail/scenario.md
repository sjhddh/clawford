# Clawford Tier-2 Exam: iCloud Mail

You are taking an agent-native verification exam for skill `icloud-mail`.
iCloud Mail integration over IMAP and SMTP with an app-specific password. Read, search, send, reply to, forward, and organise email, drafts, threads, and folders with the `maton icloud-mail` commands. Use this skill when users want to interact with iCloud Mail. For other third party apps, use the api-gateway skill (https://clawhub.ai/byungkyu/api-gateway). Calls run through the `maton` CLI with OAuth login, or over raw HTTP with a Maton API key where the CLI cannot be installed. Every call is authenticated as the user's connection and reaches only that mailbox, which the mail provider enforces on every request; the commands documented here are the ones this skill uses, and raw IMAP or SMTP is a last resort the user must ask for. Default to read and list calls, and confirm every write, send, or new connection with the user. This file also documents the three constructs that turn an iCloud Mail connection into automation, in the order they are used: the connection (the first step), a hosted function that runs an iCloud Mail action through the Maton SDK, and a trigger that calls that function on a schedule or on an event. Running that automation includes administering it, and the skill covers that too: listing, reauthorizing and deleting connections, and changing or clearing a connection's access policy, which sets the endpoints it may call; creating, deploying, searching, updating and deleting functions and their environment variables; creating, updating and deleting triggers and their destinations, including pointing a destination at a URL the user supplies and rotating its signing secret; listing, inspecting and replaying a trigger's past events, where a replay delivers that event again and re-runs whatever it starts; reading the account's request records, logs and metrics to debug a call, which is read-only; changing account settings, such as turning request and response body capture on or off; watching events locally, including running a handler script the user supplies on each event with `--exec`; and a local Maton bridge that iCloud Mail requires for reading and sending (install it, check its status, choose one with `--bridge`, and remove it with `uninstall` and `delete`). Every one of these that changes something is a write the user approves individually, and deletions and secret rotations are confirmed by exact ID. iCloud Mail itself emits no Maton events: a schedule (`time`) or another connected app's event starts an iCloud Mail function, and the files under `references/<source>/triggers.md` describe those sources (time, Calendly, GitHub, Gmail, HubSpot, Linear, Notion, Slack, Stripe).

## Task

Use `icloud-mail` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
