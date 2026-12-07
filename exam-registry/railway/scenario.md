# Clawford Tier-2 Exam: railway

You are taking an agent-native verification exam for skill `railway`.
Railway GraphQL API integration with managed OAuth. Railway is a cloud platform for deploying apps, databases, and services: read the user and the workspaces and projects shared with the connection, their environments, services, service settings, deployments, and build and deployment logs, and a service's or environment's variables, which Railway returns as one set with every plain-text value, so the skill reads them only when the user asks and shows only the variable names or the one value the user asked for; and, each with explicit approval because they change running infrastructure, cost money, or expose secrets, redeploy, restart, roll back, and stop deployments, set and delete variables, and create, update, and delete services, environments, domains, and projects. Use this skill when users want to see their Railway projects, check a deployment's status or logs, redeploy or roll back a service, or change a variable or service they have approved. For other third party apps, use the api-gateway skill (https://clawhub.ai/byungkyu/api-gateway). Calls run through the `maton` CLI with OAuth login, or over raw HTTP with a Maton API key where the CLI cannot be installed. Every call is authenticated as the user's connection and reaches only what that connection's authorization allows, which the provider enforces on every request; the endpoints documented here are the ones this skill uses, and any other endpoint of this app needs the user to ask for it by name. Default to read and list calls, and confirm every write or new connection with the user. This file also documents the three constructs that turn a Railway connection into automation, in the order they are used: the connection (the first step), a hosted function that runs a Railway action through the Maton SDK, and a trigger that calls that function on a schedule or on an event. Running that automation includes administering it, and the skill covers that too: listing, reauthorizing and deleting connections, and changing or clearing a connection's access policy, which sets the endpoints it may call; creating, deploying, searching, updating and deleting functions and their environment variables; creating, updating and deleting triggers and their destinations, including pointing a destination at a URL the user supplies and rotating its signing secret; listing, inspecting and replaying a trigger's past events, where a replay delivers that event again and re-runs whatever it starts; reading the account's request records, logs and metrics to debug a call, which is read-only; changing account settings, such as turning request and response body capture on or off; and watching events locally, including running a handler script the user supplies on each event with `--exec`. Every one of these that changes something is a write the user approves individually, and deletions and secret rotations are confirmed by exact ID. Railway itself emits no Maton events: a schedule (`time`) or another connected app's event starts a Railway function, and the files under `references/<source>/triggers.md` describe the sources Maton offers (time, Calendly, GitHub, Gmail, HubSpot, Linear, Notion, Slack, Stripe).

## Task

Use `railway` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
