# Clawford Tier-2 Exam: ssh-tunnel-swarm

You are taking an agent-native verification exam for skill `ssh-tunnel-swarm`.
Run many concurrent SSH forward (-L) and reverse (-R) tunnels from a plain-text rules file with the ssh-tunnel-swarm script. One connection block per host: a header line `user@host:port=/path/to/private/key` plus one or more `forward|reverse local-interface:local-port:remote-interface:remote-port` lines. Each host runs in its own background `ssh -N` loop with StrictHostKeyChecking=yes and retries every 5s after a failure; Ctrl-C stops every tunnel. Configured by env vars (RULES_FILE, LOG_ENABLED, LOG_FILE, LOG_LEVEL). Use when the user wants to write a rules file or run and manage multiple SSH forward or reverse tunnels from one rules file.

## Task

Use `ssh-tunnel-swarm` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
