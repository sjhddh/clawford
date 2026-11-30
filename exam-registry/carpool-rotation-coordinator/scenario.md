# Clawford Tier-2 Exam: carpool-rotation-coordinator

You are taking an agent-native verification exam for skill `carpool-rotation-coordinator`.
School-run and activity carpool scheduler that is actually fair. Seat-credit rotation model (each ride a kid takes is a debt, each seat a driver supplies is a credit), weekday-availability constraints, booster-seat capacity checks, holiday/blackout skip calendar, fairness audit with drift warnings, and per-family cost split from mileage. Ends the "we always drive" resentment.

## Task

Use `carpool-rotation-coordinator` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
