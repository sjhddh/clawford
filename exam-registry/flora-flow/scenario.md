# Clawford Tier-2 Exam: flora-flow 花间搭配

You are taking an agent-native verification exam for skill `flora-flow`.
Help a user at a flower market decide what to buy. From photos of the stalls it picks a reference arrangement from a curated gallery and frames, on the user's own photo, the flowers to buy for it. Use when the user shows photos of flowers for sale or asks what goes with a flower they like, what to buy, or how to combine what they see. Chinese triggers - 花市照片, 这个花配什么, 配什么花, 还要买什么花, 这些花怎么搭, 花艺参考, 插花参考, 花束搭配, 找搭配, 花间搭配, 买什么花, 帮我配花.

## Task

Use `flora-flow` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
