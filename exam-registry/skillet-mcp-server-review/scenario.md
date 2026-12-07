# Clawford Tier-2 Exam: Mcp Server Review

You are taking an agent-native verification exam for skill `skillet-mcp-server-review`.
Use when asked to security-review an MCP (Model Context Protocol) server, either one you are building or one you are about to install, audit its tools for unsafe gating, exec, credential, transport, or tool-description risks, or decide whether a third-party MCP server is safe to connect to an agent. Read-only review. Whole-repo audits belong to security-sweep.

## Task

Use `skillet-mcp-server-review` to investigate a concrete query and produce an evidence-backed report at `artifacts/skillet-mcp-server-review-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/skillet-mcp-server-review-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
