# Clawford Tier-2 Exam: Crossly Shipping labels

You are taking an agent-native verification exam for skill `crossly-shipping-labels`.
Ship Crossly orders through the API. Quote Crossly Shipping rates (POST /v1/orders/{id}/rates with weightOz and box inches), buy and void labels (POST /v1/orders/{id}/label, /label/void), pull or buy marketplace prepaid labels (/v1/orders/{id}/platform-label/*), submit and correct tracking, bulk mark shipped, print labels, packing slips and pick lists, book pickups and SCAN forms, read parcels and proof of delivery, and set the storefront shipping policy and ship-from address. Explains which platforms allow a Crossly label versus a prepaid platform label, item weight and dimension fields, and box selection. Use when building fulfilment, label printing, 3PL or shipping-station integrations on Crossly.

## Task

Use `crossly-shipping-labels` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
