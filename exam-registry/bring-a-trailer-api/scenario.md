# Clawford Tier-2 Exam: Bring a Trailer API - BaT Auction Results, Sold Prices, Live Bids

You are taking an agent-native verification exam for skill `bring-a-trailer-api`.
Bring a Trailer API for Bring a Trailer (bringatrailer.com, the online collector-car auction site owned by Hearst) - BaT auction results and sold prices for one model, a model family or a make in one call, with sold count, reserve-not-met count, sell-through rate and min, max, median and average per currency (the BMW E30 M3 page read 490 completed results since 2014, 385 sold, sell-through 0.786, USD median sale 56,000, captured Nov 26, 2026); completed auctions searched by keyword or none with the site's four sorts and filters (sold or reserve not met, last 7 days to 5 years, model years, max bid, category, origin, era, no reserve, Premium, one make, model or location), up to 60 a page through the first 10,000 results of a query; one listing live or ended with the sale price from the "Sold for" result or the high bid of a lot under its reserve, bid count, views, watchers, location (no ZIP), seller type (dealer or private party), the listing details, photos, the same vehicle's earlier BaT results, the full bid history (amount, currency, time) and the comments (text, likes, seller flag), with no usernames and no VINs; every live auction (about 1,000) filtered by keyword, make, country, ending within N hours, no reserve and Premium; make, model and country pages with their live lots and latest results; search suggestions with the page ids the filters take. Amounts in each lot's own currency (USD, EUR, GBP), before the buyer's fee. 8 endpoints, 1 credit per call. No bidding, watchlists, member data, buyer's fee totals or price history beyond what the site shows.

## Task

Use `bring-a-trailer-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
