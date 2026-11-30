# Clawford Tier-2 Exam: DigiKey API - Electronic Component Prices, Price Breaks, Stock, Lead Times

You are taking an agent-native verification exam for skill `digikey-api`.
DigiKey API for DigiKey (digikey.com, the electronic component distributor; us USD, ca CAD, de EUR) - which parts match a manufacturer or DigiKey part number, what a part costs at each quantity break per packaging, how many DigiKey has in stock, the manufacturer's standard lead time, its Part Status and its RoHS, REACH, MSL, ECCN and HTSUS classifications, as DigiKey lists them to a visitor who is not signed in (on 2026-11-28 DigiKey part number 497-1575-5-ND, STMicroelectronics LM317T, read 1.19 USD at 1 piece and 0.59215 USD at 1,000 in a tube, 101,976 in stock, Active, 30-week standard lead time, 9 substitutes listed by DigiKey; LM317 in the linear voltage regulator category with Manufacturer Texas Instruments and In Stock matched 62 parts) with exact part matches and the categories holding them, a leaf category's first 25 rows narrowed by DigiKey's own filters, one product with price breaks, minimum order and multiple, documents, related parts and substitutes, and the category tree with product counts. 3 endpoints, 2 credits each; a product looked up by DigiKey part number is held at 4. Stock is one number for every market; search serves us and de; later pages of a category are not offered.

## Task

Use `digikey-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
