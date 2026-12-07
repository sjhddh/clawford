# Clawford Tier-2 Exam: AI Visibility Audit - Answer-Engine Readiness (GEO, robots.txt, quotability)

You are taking an agent-native verification exam for skill `geo-scan`.
Audit the answer-engine readiness (ChatGPT, Perplexity, Claude, Gemini, AI Overviews) of one public website URL and produce a prioritised fix list. Use when someone gives a public site or page URL and asks whether AI engines can crawl, cite or quote it, or wants its robots.txt / snippet-permission / schema check or quotability score. Private, intranet and loopback hosts are refused by default; the only override is the --allow-private flag typed explicitly on the command line, which widens the http(s) address check to private ranges, prints a warning and records public_only=false in the report - never passed by the Hermes plugin, and ftp, file and all other URL schemes stay refused even with it - as do link-local and cloud-metadata (169.254.169.254, fe80::), all-zero, multicast and reserved addresses, which are refused whichever way the flag sits. Not for - JS-rendered SPAs, SEO keyword research, writing content to beat competitors. English and German quotability scoring. No API key, no account, Python stdlib only.

## Task

Use `geo-scan` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
