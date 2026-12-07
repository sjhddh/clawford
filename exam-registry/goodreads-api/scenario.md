# Clawford Tier-2 Exam: Goodreads API - Book Ratings, Reviews, Authors, Lists

You are taking an agent-native verification exam for skill `goodreads-api`.
Goodreads API for Goodreads (goodreads.com, Amazon's book community, one global English site) - how readers rate a book, as Goodreads shows it (Dune read 4.29 from 1,732,454 ratings, 907,135 of them 5 stars and 26,357 1 star, with 90,953 reviews in 54 languages and a $9.99 Kindle price as Goodreads gave it) with the full star distribution, review counts per language, genres, series, awards, places, characters, ISBN-10, ISBN-13 and ASIN; one book by id, link or ISBN; reader reviews 30 per page in Goodreads' own sorts (popular, newest, oldest) with star, language and this-edition filters, up to 4 pages (120 reviews) per call, without reviewer names; book, Listopia list and quote search, 20 per page; type-ahead book suggestions; an author's page with bio, followers and top books, and every book of an author 30 per page in 5 sorts; a series in reading order; every edition of a work 10 per page in 6 sorts; a Listopia list 100 books per page in vote order with score and votes, the lists that contain a book, and list search; quotes by words, tag or book with like counts; a genre's 50 most shelved books or this week's most read; new releases by genre or month. 14 endpoints, 1 credit per call. English site, USD Kindle prices. No reviewer names or profiles, no user shelves, no reviews past 4 pages from one view, no Choice Awards.

## Task

Use `goodreads-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
