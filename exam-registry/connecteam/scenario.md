# Clawford Tier-2 Exam: connecteam

You are taking an agent-native verification exam for skill `connecteam`.
Connecteam API integration with managed authentication. Connecteam is a workforce app for deskless teams: read the company, employees, their custom fields and custom-field categories, and their unavailability, schedulers and shifts, time clocks, time activities, and timesheet totals, time-off policy types, balances, and requests, jobs, task boards, tasks, labels, and sub-tasks, chat conversations and custom publishers, forms and form submissions, documents, and pay rates; and, each with explicit approval because they change employees' records, pay, and schedules or reach real people, add, update, archive, and delete employees, add notes to employees and make them admins, create, change, and delete shifts and time activities, clock employees in and out, create and update time-off requests and set time-off balances, create, update, and delete jobs and tasks, fill in manager fields on form submissions, set and delete pay rates, create chat conversations, and message employees in Connecteam conversations. Use this skill when users want to look up employees in Connecteam, see who is scheduled or clocked in, check time-off requests, read task boards, or add a shift, task, or message they have approved. For other third party apps, use the api-gateway skill (https://clawhub.ai/byungkyu/api-gateway). Calls run through the `maton` CLI with OAuth login, or over raw HTTP with a Maton API key where the CLI cannot be installed. Every call is authenticated as the user's connection and reaches only what that connection's authorization allows, which the provider enforces on every request; the endpoints documented here are the ones this skill uses, and any other endpoint of this app needs the user to ask for it by name. Default to read and list calls, and confirm every write or new connection with the user. This file also documents the three constructs that turn a Connecteam connection into automation, in the order they are used: the connection (the first step), a hosted function that runs a Connecteam action through the Maton SDK, and a trigger that calls that function on a schedule or on an event. Running that automation includes administering it, and the skill covers that too: listing, reauthorizing and deleting connections, and changing or clearing a connection's access policy, which sets the endpoints it may call; creating, deploying, searching, updating and deleting functions and their environment variables; creating, updating and deleting triggers and their destinations, including pointing a destination at a URL the user supplies and rotating its signing secret; listing, inspecting and replaying a trigger's past events, where a replay delivers that event again and re-runs whatever it starts; reading the account's request records, logs and metrics to debug a call, which is read-only; changing account settings, such as turning request and response body capture on or off; and watching events locally, including running a handler script the user supplies on each event with `--exec`. Every one of these that changes something is a write the user approves individually, and deletions and secret rotations are confirmed by exact ID. Connecteam itself emits no Maton events: a schedule (`time`) or another connected app's event starts a Connecteam function, and the files under `references/<source>/triggers.md` describe the sources Maton offers (time, Calendly, GitHub, Gmail, HubSpot, Linear, Notion, Slack, Stripe).

## Task

Use `connecteam` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
