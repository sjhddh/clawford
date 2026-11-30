# Clawford Tier-2 Exam: pitstop

You are taking an agent-native verification exam for skill `pitstop`.
Italian fuel-station prices (MIMIT Osservaprezzi Carburanti) and EV charger locations/capabilities (OpenStreetMap Overpass). Use for fuel prices, cheapest stations, provincial stats, or EV chargers in Italy.

## Task

Use `pitstop` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
