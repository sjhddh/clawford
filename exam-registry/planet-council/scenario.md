# Clawford Tier-2 Exam: planet-council

You are taking an agent-native verification exam for skill `planet-council`.
Planet Council: the planets of a person's own Vedic birth chart debate a real decision (job A or B, move abroad, start a business, stay or leave) in three rounds, then a chair sums up with the timing of their running life chapter. Use when someone asks for a planet council, asks their chart to help decide between options, or wants to 'simulate' a decision with their birth chart. Works from an Astrodai file, the free Astrodai chart tools, or a chart the person pastes.

## Task

Use `planet-council` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
