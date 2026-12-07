# Clawford Tier-2 Exam: amazon-shopper

You are taking an agent-native verification exam for skill `tinker-amazon-shopper`.
Amazon shopping that ends in a decision, not a page of links. It tries several phrasings of your query, reads the size and strength out of each listing, and ranks on the number that decides the buy: €/kg of active ingredient, €/GB, €/kg. Only products whose page says they can be bought are ranked; the ones it could not check are listed apart as unknown. A strength counts only when the listing states it or you confirm it. It reads the public pages of amazon.es with no account and no cookies, and has no code that buys, logs in or changes anything. To understand a listing it sends product titles, page text and sometimes the product photo to a command-line LLM client that runs with no tools (claude by default, AMAZON_SHOPPER_LLM_CMD picks another or none) and uses the account that client is signed in to. Optional and off until you set it up: Apify, a paid scraper that receives your search terms, with your own token or through a local Secret Keeper proxy. Use when the user asks "find me X on Amazon and tell me the best deal" or "best price per kg/GB of X". Not for live price tracking or anything that needs your account. It copies the delivery text a search page shows to a visitor with no account, which is not a promise for your address. Built for the TinkerClaw fork: github.com/globalcaos/tinkerclaw.

## Task

Use `tinker-amazon-shopper` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
