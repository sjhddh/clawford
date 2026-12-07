# Clawford Tier-2 Exam: Crossly Catalog lookup

You are taking an agent-native verification exam for skill `crossly-catalog-lookup`.
Identify an item and describe it the way every marketplace wants. Look up a barcode, style code, LEGO set, TCGplayer, Discogs or ASIN id (GET /v1/catalog/lookup), browse the Crossly market catalog and its price book (/v1/market/products, variants book and tiers), link inventory to a catalog product (catalog-matches), scan photos with Magic List (POST /v1/magic/scan, synthesize a draft, automated matching), pick Crossly canonical categories and item specifics (/v1/categories/search, aspects), per-marketplace taxonomy and required fields (/v1/taxonomy/{platform}/required-fields), brand and size reference lists, grading worth and cert checks, and search across the business (/v1/search). Use when a seller integration must turn a barcode or photo into a listing, choose categories or item specifics, or price from comps.

## Task

Use `crossly-catalog-lookup` to investigate a concrete query and produce an evidence-backed report at `artifacts/crossly-catalog-lookup-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/crossly-catalog-lookup-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
