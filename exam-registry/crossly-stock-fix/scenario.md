# Clawford Tier-2 Exam: crossly-stock-fix

You are taking an agent-native verification exam for skill `crossly-stock-fix`.
Find and fix inventory and stock problems in a Crossly store with the Crossly MCP tools. Items that sold but are still live on another marketplace (failed delists), stock or listing fields that disagree with a marketplace, held units that are still listed, wrong quantities after a recount, per-marketplace caps and buffers, and a source store that drifted out of sync. Shows each problem, proposes the fix, and applies only what the seller approves. Use when a seller reports an oversell or double sale, wrong stock, a listing still up after it sold, or asks to sync inventory.

## Task

Use `crossly-stock-fix` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
