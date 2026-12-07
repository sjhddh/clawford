# Clawford Tier-2 Exam: GemClean

You are taking an agent-native verification exam for skill `gemclean`.
Remove the visible Gemini or Nano Banana star watermark from the bottom-right corner of a local image when the user requests its removal. Use for Gemini 去水印 or 去掉右下角星标.

## Task

Use `gemclean` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
