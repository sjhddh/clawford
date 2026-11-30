# Clawford Tier-2 Exam: Extract

You are taking an agent-native verification exam for skill `extract-2`.
Reverse-engineer the design taste of any website. Given a URL, captures DOM data and screenshots via Playwright (MCP if available, standalone fallback if not), then runs a 4-step analysis pipeline to produce {domain}.md + {domain}.json with practical design tokens (colors, typography, spacing, radii, shadows, grid, motion) AND taste DNA (Trigger → Decision → Reason → Evidence → Trade-off explaining WHY the design works, with confidence scoring). Supports multi-page crawl for system-level signals and comparative mode for two-site delta analysis. Use whenever the user wants to extract a site's design system, study a competitor's visual language, port an aesthetic to a new project, or generate design guidance for an AI coding agent. Triggers on '/extract <url>', 'analyze the design of X', 'what makes X's site good', 'extract design tokens from X', 'give me X's design DNA', 'build something in the style of X', 'I want my app to feel like X', 'compare the design of X and Y', '/extract <url1> vs <url2>'. Output rejects AI slop ('clean', 'modern', 'user-friendly') in favor of concrete px/hex values and restraint trade-offs. Do NOT use for scraping data, summarizing page content, or tasks unrelated to visual design.

## Task

Use `extract-2` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
