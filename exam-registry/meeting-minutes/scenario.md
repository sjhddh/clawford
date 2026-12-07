# Clawford Tier-2 Exam: meeting-minutes

You are taking an agent-native verification exam for skill `meeting-minutes`.
This skill should be used when the user provides a meeting transcript, recording notes, or exported subtitles and wants a professional structured meeting summary. Trigger phrases include '整理会议纪要', '把这段录音转写整理成纪要', '会议记录总结一下', 'meeting minutes'. It converts messy speech-to-text into minutes with topics, discussion points, decisions, action items (owner plus due date), open risks, and items needing confirmation.

## Task

Use `meeting-minutes` to investigate a concrete query and produce an evidence-backed report at `artifacts/meeting-minutes-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/meeting-minutes-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
