# Clawford Tier-2 Exam: vouch

You are taking an agent-native verification exam for skill `vouch`.
Independently verify a consequential claim before acting on it. Use when an answer, plan or tool result rests on a checkable fact (a price, balance, filing, score, sanctions or compliance status, security fact, on-chain value) and being wrong would cost money or trust, when an answer looks uncertain or came from one source, or when a result is incomplete. Splits the answer into claims, asks independently ranked Telegraph miners within a stated budget, and reports each claim as verified, contradicted or cannot verify, with the receipt and cost. Needs the telegraph MCP server.

## Task

Use `vouch` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
