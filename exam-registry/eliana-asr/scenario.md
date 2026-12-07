# Clawford Tier-2 Exam: Eliana ASR

You are taking an agent-native verification exam for skill `eliana-asr`.
Transcribe Vietnamese speech to text locally on a CPU with Eliana-ASR-1.0-vi (353M parameters). Any length, WAV/FLAC/OGG/MP3 (M4A and video with ffmpeg); the audio never leaves the machine.

## Task

Use `eliana-asr` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
