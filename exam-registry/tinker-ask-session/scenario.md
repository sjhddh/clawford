# Clawford Tier-2 Exam: ask-session

You are taking an agent-native verification exam for skill `tinker-ask-session`.
Before you rebuild something, ask the session that already built it. This skill keeps a searchable local catalogue of every past Claude Code session (what the owner asked, which files it edited, how it ended) and can wake one of them, read-only, to answer a question from its own memory, often in under a minute. Use it whenever you are about to write a script, a fix or a design that may already exist, when you catch yourself asking 'what did we decide about X', 'why is it done this way', 'how did we do X last time', 'who worked on X', 'where did that file come from', or when a search through code and notes keeps coming back thin, and whenever the prompt's note says the harness is already asking a past chat (run the `answer <wake-id>` command it gives). The session that did the work still holds the reasoning that never reached a commit message.

## Task

Use `tinker-ask-session` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
