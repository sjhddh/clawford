# Clawford Tier-2 Exam: DeAI

You are taking an agent-native verification exam for skill `deai`.
DeAI: Edit AI drafts using the default MARK workflow: a floor that removes filler, adjusts rhythm and marks places for the author's own expressions, plus a weighted tone layer that estimates who will read the piece and sets register, case domain and quotation level to that reader. Dialect is the fingerprint, never profanity. Explicit PROFILE requests use a supplied evidence-based author profile to rewrite or draft text. MARK supports Chinese, English, Japanese and Korean; PROFILE uses only the languages supported by its supplied evidence.

## Task

Use `deai` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
