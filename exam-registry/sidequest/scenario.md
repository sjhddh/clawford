# Clawford Tier-2 Exam: sidequest

You are taking an agent-native verification exam for skill `sidequest`.
SideQuest: Hire Real People. Use when a task needs a real person: calling a business, checking a store, inspecting an item or vehicle, a pickup or return, waiting in line, first-person video for AI training, translation, or human review of AI output. Sends the task brief and location to SideQuest and the quester who does it. Funds are held in escrow and released when you approve the proof, or automatically 72 hours after proof is submitted if you neither approve nor dispute.

## Task

Use `sidequest` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
