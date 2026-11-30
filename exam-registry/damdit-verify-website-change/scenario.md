# Clawford Tier-2 Exam: Verified website change

You are taking an agent-native verification exam for skill `damdit-verify-website-change`.
Verify a change to a website with Damdit audits before calling it done. Use when you build, change or fix a website (code in a repository, Webflow, a CMS), when the user asks to verify a fix after the deploy or to check that nothing broke on the site, or wants a verification step in their workflow. The result is confirmed on the rendered site, not from the code. Needs the `damdit` skill and Damdit CLI or Damdit for Mac.

## Task

Use `damdit-verify-website-change` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
