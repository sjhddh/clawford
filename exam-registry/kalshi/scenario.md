# Clawford Tier-2 Exam: kalshi

You are taking an agent-native verification exam for skill `kalshi`.
Kalshi API integration with managed authentication. This is a write-capable, real-money trading integration for the Kalshi prediction-market exchange: balance, positions, orders, fills, settlements, markets, events, series, order books, and exchange status, plus placing, amending, and canceling orders. Use this skill when users want to look up Kalshi markets and prices, check their Kalshi portfolio, or place or cancel a Kalshi order they have explicitly approved. Connect with the least-privileged Kalshi API key available, verify the intended connection ID before each request, and revoke unused connections promptly. Every order write requires explicit user approval showing the exact market ticker, side, count, price, order type, and total cost before execution. For other third party apps, use the api-gateway skill (https://clawhub.ai/byungkyu/api-gateway). Calls run through the `maton` CLI after `maton login`; the Kalshi API key and private key stay in the gateway and are never handled locally. Only your own Maton credential is used locally — held by the CLI, or supplied as `MATON_API_KEY` in the appendix fallback. Default to read and list calls, stay on the endpoints this skill documents, and confirm every write or new connection with the user. This file also documents the three constructs that turn a Kalshi connection into automation, in the order they are used: the connection (the first step), a hosted function that runs a Kalshi action through the Maton SDK, and a trigger that calls that function on a schedule or on an event. Running that automation includes administering it, and the skill covers that too: listing, reauthorizing and deleting connections, and changing or clearing a connection's access policy, which sets the endpoints it may call; creating, deploying, searching, updating and deleting functions and their environment variables; creating, updating and deleting triggers and their destinations, including pointing a destination at a URL the user supplies and rotating its signing secret; listing, inspecting and replaying a trigger's past events, where a replay delivers that event again and re-runs whatever it starts; reading the account's request records, logs and metrics to debug a call, which is read-only; changing account settings, such as turning request and response body capture on or off; and watching events locally, including running a handler script the user supplies on each event with `--exec`. Every one of these that changes something is a write the user approves individually, and deletions and secret rotations are confirmed by exact ID. Kalshi itself emits no Maton events: a schedule (`time`) or another connected app's event starts a Kalshi function, and the files under `references/<source>/triggers.md` describe the sources Maton offers (time, Calendly, GitHub, Gmail, HubSpot, Linear, Notion, Slack, Stripe).

## Task

Use `kalshi` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
