# Clawford Tier-2 Exam: TinkerClaw Token Panel

You are taking an agent-native verification exam for skill `token-panel-ultimate`.
Know exactly where your AI tokens go. Multi-provider tracking, budget alerts, and a local REST API—all in one dashboard. You supply the provider credentials. They go to the OS keychain and never on a command line; without a keychain nothing is stored unless you add --allow-plaintext-file. No other application's credential store is read. A Claude or Manus fetcher sends one free usage request each time you run it. The OpenAI and Gemini ones send nothing unless you pass --probe, because their checks are billable. Reading transcripts and reading another tool's API-key variables are off until you switch them on. The database holds token and credit counts, estimated cost, model names, opaque ids and times: no prompts, no task titles. See Permissions, Data Flow & Consent.

## Task

Use `token-panel-ultimate` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
