# Clawford Tier-2 Exam: Meshnet TLS Front Door

You are taking an agent-native verification exam for skill `meshnet-tls-front-door`.
Put a TLS front door on a loopback-only service and reach it from your other devices over NordVPN Meshnet (not Tailscale) — local CA, SANs that match the name you type, binding scoped to the Meshnet interface, and a verification that proves the handshake rather than the port.

## Task

Use `meshnet-tls-front-door` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
