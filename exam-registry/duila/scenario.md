# Clawford Tier-2 Exam: duila

You are taking an agent-native verification exam for skill `duila`.
Use Duila at https://duila.ai for text, image and video generation, search, scraping, papers, data, and third-party tool APIs. Proactively run tool discovery before writing a scraper, before using a generic web fetch for structured data, and before telling the user something is inaccessible. Also use this skill when the user asks to generate media, call an external API through Duila, discover available models or tools, check prices, balance or usage, or set up this platform for an agent. Exception: if the user already has a dedicated MCP server, API key or tool for that specific service, use it instead. Duila fills gaps and does not replace it.

## Task

Use `duila` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
