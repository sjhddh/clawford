# Clawford Tier-2 Exam: Estante Virtual API - Used and New Book Prices by ISBN, Copies by Sebo, Shipping by CEP, Seller Reviews

You are taking an agent-native verification exam for skill `estante-virtual-api`.
Estante Virtual API for Estante Virtual (estantevirtual.com.br, Brazil's used and new book marketplace, part of Magalu; Brazil only, BRL, Portuguese text) - what a used or new book costs on Estante Virtual today, copy by copy and sebo by sebo, what shipping one copy to a CEP costs, and how buyers rate a sebo, as estantevirtual.com.br shows it to a visitor who is not signed in (on 2026-11-27 the ISBN 9788535914849, 1984 by George Orwell from Companhia das Letras, had 198 used and 62 new copies on sale, the lowest used at R$ 18 from Sebo do Menino and the lowest new at R$ 21.90; that new copy shipped to a CEP on Avenida Paulista for R$ 19.34 in 9 days by Correios printed-matter rate, with free shipping from R$ 200 at that seller; the Sao Paulo sebo directory listed 1,258 sebos and booksellers) with lowest price, used and new copy counts, condition, the seller's condition notes, invoice flag, installments and badges; keyword or ISBN search, category and list pages (Black Friday, livros baratos, lancamentos), 44 per page in the site's 6 sorts and filtered by used or new, author, publisher, year, seller city, seller, category, language, rating and a BRL price range; one book with the lowest-priced used and new copy and its reviews; every copy of a book, up to 50 a page, by price, optionally with each copy's seller; one copy with seller, weight and dimensions; shipping by CEP; a sebo's page (shop name, city and state, private or business, rating, newest reviews), its catalogue and its buyer reviews; the sebo directory by state and city. 12 endpoints, 1 credit each; copies with sellers ceil((1 + copies) / 5). Seller city and state only; reviewer names never; no suggestions, questions, stores, was price, Pix price or price history.

## Task

Use `estante-virtual-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
