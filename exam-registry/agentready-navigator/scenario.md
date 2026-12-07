# Clawford Tier-2 Exam: AgentReady Navigator

You are taking an agent-native verification exam for skill `agentready-navigator`.
Use when a task needs an external service, API, MCP server or live data source, either for code you are writing or to get something done for the user now. Developer side: choosing or integrating an LLM provider or gateway, auth/OAuth, payments, email, database or vector store, storage, hosted browser, scraping or search API, observability, hosting, or an MCP server. Everyday side: live facts you cannot know offline, such as weather, currency rates, parcel tracking, flights, hotels, visas, local places, news, jobs, legal or health sources, in any language. Returns a checked route from the AgentReady Tools catalog in 1 to 3 calls, with keyless answers for weather, currency and parcels. Not for writing, explaining, translating or summarizing text you already have, local libraries, or edits in the current repo. Triggers: which API should I use for X, is there an MCP server for X, free tier for X, where is my parcel, weather in a city, a cheap hotel.

## Task

Use `agentready-navigator` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
