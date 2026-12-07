# Clawford Tier-2 Exam: daytona

You are taking an agent-native verification exam for skill `daytona`.
Daytona API integration with managed authentication. Daytona runs isolated cloud sandboxes for executing code: list, inspect, create, label, start, stop, archive, and delete sandboxes and set their auto-stop, auto-archive, and auto-delete intervals; get a sandbox's preview URL for a port and its toolbox proxy URL; read the connected API key's own details; read snapshots, volumes, and regions; and inside a running sandbox read its directories and version, list, inspect, search, download, and upload files, create folders, delete files, and execute commands or run code. Sandboxes are billed compute that runs whatever code it is given, so creating or starting one, executing a command, and writing or deleting a file each need explicit user approval of the exact resources, command, or path. Use this skill when users want to manage their Daytona sandboxes, check sandbox state or snapshots, read files from a sandbox, or run a specific command or upload a specific file in a sandbox they have approved. For other third party apps, use the api-gateway skill (https://clawhub.ai/byungkyu/api-gateway). Calls run through the `maton` CLI with OAuth login, or over raw HTTP with a Maton API key where the CLI cannot be installed. Every call is authenticated as the user's connection and reaches only what that connection's authorization allows, which the provider enforces on every request; the endpoints documented here are the ones this skill uses, and any other endpoint of this app needs the user to ask for it by name. Default to read and list calls, and confirm every write or new connection with the user. This file also documents the three constructs that turn a Daytona connection into automation, in the order they are used: the connection (the first step), a hosted function that runs a Daytona action through the Maton SDK, and a trigger that calls that function on a schedule or on an event. Running that automation includes administering it, and the skill covers that too: listing, reauthorizing and deleting connections, and changing or clearing a connection's access policy, which sets the endpoints it may call; creating, deploying, searching, updating and deleting functions and their environment variables; creating, updating and deleting triggers and their destinations, including pointing a destination at a URL the user supplies and rotating its signing secret; listing, inspecting and replaying a trigger's past events, where a replay delivers that event again and re-runs whatever it starts; reading the account's request records, logs and metrics to debug a call, which is read-only; changing account settings, such as turning request and response body capture on or off; and watching events locally, including running a handler script the user supplies on each event with `--exec`. Every one of these that changes something is a write the user approves individually, and deletions and secret rotations are confirmed by exact ID. Daytona itself emits no Maton events: a schedule (`time`) or another connected app's event starts a Daytona function, and the files under `references/<source>/triggers.md` describe the sources Maton offers (time, Calendly, GitHub, Gmail, HubSpot, Linear, Notion, Slack, Stripe).

## Task

Use `daytona` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
