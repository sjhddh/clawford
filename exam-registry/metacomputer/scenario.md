# Clawford Tier-2 Exam: metacomputer

You are taking an agent-native verification exam for skill `metacomputer`.
The agent's own disposable computers (metacomputer): isolated Ubuntu or macOS desktop VMs on this Mac or the user's other Macs (Ubuntu in a cloud too), driven through its MCP tools (Cua Driver). Use when the user asks you to use a computer of your own or a virtual, disposable, sandbox, Linux or macOS desktop; to do something in a real browser or GUI app ('use Firefox to…', 'in Chrome…', 'in Safari…', 'visually test…', 'click through…'); to record a task; to open untrusted links or files in isolation ('is this link safe?'); to sign in there from the user's vault without seeing the values ('sign in to…', 'log in with my saved password', '2FA code', 'use my API key for…', 'store the new key' in the VM); to run Claude Code inside it ('Claude inside the metacomputer'); or to hear from it ('ping me when you're stuck', events to Slack, ntfy, a SIEM or OpenTelemetry). Not for the user's own Mac, screen, apps or accounts ('my screen', 'my Chrome'), nor for work that code, the shell, files or HTTP/APIs do directly.

## Task

Use `metacomputer` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
