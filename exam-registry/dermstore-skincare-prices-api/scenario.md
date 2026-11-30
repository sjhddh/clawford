# Clawford Tier-2 Exam: Dermstore API - Skincare Prices, Offers, Product Data

You are taking an agent-native verification exam for skill `dermstore-skincare-prices-api`.
Dermstore API for Dermstore (dermstore.com, the US skincare and beauty retailer, shipping to the US and Canada) - skincare prices and offers by brand, a product's price next to Dermstore's RRP as Dermstore gives it, discount_percent computed by Scavio from the two, and the offer text Dermstore attaches to the product (in the Holiday Beauty Event captured 2026-11-25 EltaMD read "20% Off With Code JOY + $22 Gift", Medik8 "30% Off With Code JOY + Gift", while SkinCeuticals read "Earn 10% Back + $25 Gift", double points instead of a code, as Dermstore states it); US prices in USD or Dermstore's own Canadian dollar prices with country us or ca (EltaMD UV Clear SPF 46 1.7 fl. oz. read 46 USD and 65.78 CAD); Dermstore's current offers with the code, gift, spend threshold and END time it states (no start date exists); search by keyword or Dermstore SKU, up to 200 per page, 7 sorts and filters by brand, skin type, concern, SPF band, key ingredient, preference, gender, price, rating and discount, with Dermstore's facet counts on request, mapped keywords (sunscreen, a brand, an ingredient) resolved to the page Dermstore sends them to in resolved_from; any Dermstore list page by path (category, brand, sale, an offer page, gift sets, ingredient); one product with UPC, every shade, size or strength with its own price, stock and UPC, ingredients, directions, auto-replenish discounts, loyalty points, rating, review count and the 10 latest reviews (no names); search suggestions, the 235-brand directory and the category tree. 7 endpoints, 1 credit per call. No full review feed, Q&A, member (VIP) prices, cart or code-applied prices, price history or coupon start dates.

## Task

Use `dermstore-skincare-prices-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
