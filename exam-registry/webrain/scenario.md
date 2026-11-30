# Clawford Tier-2 Exam: webrain

You are taking an agent-native verification exam for skill `webrain`.
Drive the webrain MCP scraping tools (mcp_webrain-*) like a pro — pick the right browser (real Chrome vs obscura vs lightpanda vs fetch_http), treat profile/session as execution state, handle anti-bot challenges natively (persistent profile + real Chrome + session via webrain_session, vault + TOTP — no Python sidecar), and choose the right extractor (webrain_extract{mode=autoschema|json|regex|table|jsonld|bm25}, webrain_pdf for PDFs, webrain_batch / webrain_crawl for many URLs). Use when scraping, browser automation, structured extraction, authenticated sites, or hitting anti-bot challenges.

## Task

Use `webrain` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
