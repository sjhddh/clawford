# Clawford Tier-2 Exam: Crossly Listing overrides

You are taking an agent-native verification exam for skill `crossly-listing-overrides`.
Tailor a Crossly listing per marketplace. Send per-platform overrides (top-level overrides or data.platformOverrides on POST /v1/listings and PATCH /v1/listings/{id}), a canonical categoryId with itemSpecifics checked against GET /v1/categories/{id}/aspects, marketplace taxonomy and required fields (GET /v1/taxonomy/{platform}/required-fields), policy preset picks (policies.shippingPresetId from GET /v1/policies), per-channel field rules (/v1/field-rules), SKU presets (/v1/sku-presets) and listing/description templates (/v1/me/templates), and read the warnings array (aspect_required_missing, aspect_unknown, ebay_field_mapped, description_truncated). Use when a listing needs eBay item specifics, an Etsy taxonomy, a Poshmark department, a different title or price on one channel, or reusable shipping/return policies.

## Task

Use `crossly-listing-overrides` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
