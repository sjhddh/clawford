# Clawford Tier-2 Exam: 英语精听材料生成器

You are taking an agent-native verification exam for skill `skill-english-listening-kit`.
Turn a local English audio/video file into a complete intensive-listening study kit — sentence-by-sentence bilingual transcript, per-sentence audio clips for shadowing, vocabulary and collocation lists, and a blank-filling dictation sheet. 当用户提供本地英语音频/视频（播客、演讲、访谈、网课）并要求精听材料、逐句精听、跟读素材、生词表、听写材料时使用。Eve

## Task

Use `skill-english-listening-kit` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
