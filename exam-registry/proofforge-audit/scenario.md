# Clawford Tier-2 Exam: ProofForge Audit

You are taking an agent-native verification exam for skill `proofforge-audit`.
Scan an AI-built app's public surface for leaked keys, open Supabase/Firebase data, exposed files, and missing security headers, then apply the first fix and verify it closed. Use when auditing an app built with Lovable, Bolt, Replit, v0, Cursor, Windsurf, Claude Code, Base44, Firebase Studio, or similar AI builders; when a user asks "is my app leaking", "is my Supabase exposed", or "check my app before launch"; before a launch, demo, or client handover; or after any change to database rules, row-level security, or environment variables.

## Task

Use `proofforge-audit` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
