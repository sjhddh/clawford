# Clawford Tier-2 Exam: Whisper Server (local speech-to-text)

You are taking an agent-native verification exam for skill `whisper-server`.
Set up fast, private speech-to-text for OpenClaw with a resident whisper.cpp server. Voice messages are transcribed on this machine, the Whisper model stays loaded so there is no reload per message, and nothing goes to the cloud. Use to install, check, or troubleshoot local transcription.

## Task

Use `whisper-server` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
