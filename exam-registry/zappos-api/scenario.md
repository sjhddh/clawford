# Clawford Tier-2 Exam: Zappos API - Shoe Prices, Size Stock, Reviews, 6pm Outlet

You are taking an agent-native verification exam for skill `zappos-api`.
Zappos API for Zappos (zappos.com, the US shoe and clothing store, an Amazon company) and 6pm (6pm.com, the Zappos outlet site; USD) - the price of every color and the exact warehouse units of every size, width and color as Zappos reports them (Brooks Adrenaline GTS 25, product 10002909, read 22 colors and 512 sizes, 114 in stock with 5,995 units; Grey/Blackened Pearl/Coral at $109.95 against an original $155, 29% off, 1,547 units, size 8 B - Medium 143), with UPC and ASIN per size, out-of-stock colors and sizes priced null as Zappos shows them, and reviewers' fit answers (78% felt true to size, 84% true to width); keyword or whole-catalog search with one value per facet (brand, gender, category, size, width, color, price band, on sale, any attribute) sorted by relevance, price, percent off, rating, newest or best sellers, up to 100 per page to page 2,000 (running shoes read 7,142 results), plus a sale mode by percent off; one product by product id, style id, stock id or ASIN; customer reviews 25 per page with comfort, look, size, width and arch ratings and no reviewer names (Hoka Bondi 9 read 2,558 reviews); every customer question with answers and Zappos staff answers flagged; the lowest price Zappos gives for each color (never a dated low); the department, category and subcategory tree with counts; search suggestions. 6pm for search, product, categories and suggestions (prices and stock differ from zappos.com). 7 endpoints, 1 credit per call. No stores or store stock, no reviews or questions on 6pm, no price history, no checkout.

## Task

Use `zappos-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
