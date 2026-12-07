# Clawford Tier-2 Exam: crossly-crosspost

You are taking an agent-native verification exam for skill `crossly-crosspost`.
Crosspost a listing to several marketplaces (Poshmark, eBay, Mercari, Depop, Etsy, Grailed, Vinted, Whatnot, Shopify and more) through the Crossly API. Create the inventory item, POST /v1/listings with platforms + data, read jobs, skipped and warnings, then watch the listing.published / listing.publish_failed webhooks or poll platformListings until each platform is live, then update (PATCH) or delist (DELETE). Use when code or an agent needs to publish, reprice, edit or delist Crossly listings.

## Task

Use `crossly-crosspost` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
