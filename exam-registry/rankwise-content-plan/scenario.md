# Clawford Tier-2 Exam: Rankwise: content plan

You are taking an agent-native verification exam for skill `rankwise-content-plan`.
Build a content plan from a Rankwise workspace. It reads Search Console clicks and impressions, the ranked content opportunities (questions AI engines answer without citing the brand), the uncited tracked questions and the Content Planner, then proposes the next articles and adds them to the planner only after the user agrees. Use it when the user asks what to write next, how to get cited by AI engines more often, or to plan the next month of articles.

## Task

Use `rankwise-content-plan` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
