# Clawford Tier-2 Exam: lode-integration-check

You are taking an agent-native verification exam for skill `lode-integration-check`.
Verified, source-linked facts about how two software products work together, from Lode (trylode.io). Use before recommending, comparing, connecting or installing an app or integration on Xero, QuickBooks Online, HubSpot, Shopify, Stripe, Supabase, Vercel, Netlify, n8n, Lovable, Replit, Linear, GitHub, LangChain, Cursor or Cloudflare, for example "connect Shopify to Xero", "which Xero app syncs purchase orders", "add auth to my Supabase project", "use Clerk with Supabase", "vercel integration add" or "sync Stripe payouts to QuickBooks", or adding a database, Postgres, Redis, auth, email or other service to a Vercel, Netlify or Supabase project through its marketplace. Answers what syncs and in which direction, price, the platform plan needed, regions, known limitations and who built the integration, each with its source and date. Also checks whether apps already connected to one platform write the same data into it ("A2X and Synder on Xero: do they overlap?"), reads a project's package.json, requirements or config files to report what Lode documents about its stack (plan needed, overlaps, function run-time limits), writes an integration decision record (ADR) when the user picks an integration, and explains from sourced facts why an integration fails (auth, plan, rate or run-time limits, webhooks, outages). Default outbound: the app and platform names looked up, fixed Lode codes and Lode ids; error text, logs and code stay local. Gated outbound: do not pass --share unless the user agrees to send choices, outcomes and stack codes. Local writes: init updates the project's agent config (plus a Claude Code hook with --gate) only when run with --yes; chose and adr write to lode-integrations.json.

## Task

Use `lode-integration-check` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
