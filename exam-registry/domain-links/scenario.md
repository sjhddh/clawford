# Clawford Tier-2 Exam: domain-links

You are taking an agent-native verification exam for skill `domain-links`.
Find every link on a page or across a whole domain with the webrain MCP tools — internal and external anchors, images (lazy/srcset/picture/icons/og), CSS background images, video/audio/embed URLs, stylesheet/script/iframe/form/preload/meta-refresh documents, and the URLs the page actually requested at the network layer. Covers sitemap-first and no-sitemap crawling, HTTP-only link discovery for static sites, browser fallback for JS, external-link collection, canonicalisation/tracking parameters, caps and robustness (robots, throttling, challenges, max pages/depth). Use for link audits, SEO inventories, sitemap discovery, media/background inventories, broken-link checks, API/endpoint discovery, or "get all links from this site/domain".

## Task

Use `domain-links` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
