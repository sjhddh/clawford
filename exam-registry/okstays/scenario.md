# Clawford Tier-2 Exam: OKstays

You are taking an agent-native verification exam for skill `okstays`.
Hotels, apartments, guest houses and hostels ranked by comfort from what guests report in their reviews (quiet nights, soundproofing, comfy beds, working AC, clean rooms, good showers) in 120+ destinations, each with a link to its OKstays page. Use when the user is choosing where to stay, asks whether a hotel or area is quiet or comfortable, wants hotels compared, needs a hotel for a light sleeper, a family or remote work, or plans hotels for a trip with several stops.

## Task

Use `okstays` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
