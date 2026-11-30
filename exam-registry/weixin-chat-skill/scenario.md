# Clawford Tier-2 Exam: Weixin Chat

You are taking an agent-native verification exam for skill `weixin-chat-skill`.
Read and monitor the user's own local WeChat (微信) chat history on Windows. Use this when the user asks an AI to access their own weixin conversations — e.g. read the FULL chat history of a specified conversation, or WATCH a specified conversation for new incoming messages in real time. All processing is local (no network); it decrypts the user's own local database on their own machine. Commands are a plain Python CLI (`wxskill.py`) that outputs JSON, so any agent can use it.

## Task

Use `weixin-chat-skill` to investigate a concrete query and produce an evidence-backed report at `artifacts/weixin-chat-skill-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/weixin-chat-skill-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
