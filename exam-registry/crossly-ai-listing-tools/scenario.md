# Clawford Tier-2 Exam: Crossly Ai listing tools

You are taking an agent-native verification exam for skill `crossly-ai-listing-tools`.
Use Crossly's AI helpers on the seller's own AI provider key. Draft a whole listing from photos (POST /v1/ai/generate-listing with image URLs, POST /v1/ai/magic-listing with base64), rewrite copy (enhance-title, enhance-description, enhance-listing), guess the category from one photo, read a sourcing receipt, generate an AI product photo (POST /v1/listings/ai-image), and manage the store's AI keys and per-feature routing (/v1/ai/keys, /v1/ai/routing). Covers the monthly aiEnhancements plan limit, the 200-a-day AI image cap and the no_key / no_capability / ai_failed errors. Use when code or an agent needs AI-written titles, descriptions, tags, price suggestions or photos for Crossly listings.

## Task

Use `crossly-ai-listing-tools` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
