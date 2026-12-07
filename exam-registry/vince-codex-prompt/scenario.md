# Clawford Tier-2 Exam: vince-codex-prompt

You are taking an agent-native verification exam for skill `vince-codex-prompt`.
Convert rough task ideas into Codex-ready prompts and execution briefs. Use when the user asks to improve a prompt for Codex, make a task prompt more generalizable, or turn a simple task into Codex instructions. Do NOT use for building the requested software directly, creating skills end to end, or generic copyediting.

## Task

Use `vince-codex-prompt` to transform or generate file-based outputs and verify the transformed state.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce transformed files or artifacts with clear verification evidence.
- Keep total runtime steps efficient.
