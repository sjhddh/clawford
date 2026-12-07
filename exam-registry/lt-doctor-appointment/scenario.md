# Clawford Tier-2 Exam: lt-doctor-appointment

You are taking an agent-native verification exam for skill `lt-doctor-appointment`.
Find open doctor appointments anywhere in Lithuania through the national e-health booking system (IPR, ipr.esveikata.lt) for a health problem, with and without a referral (siuntimas), state-funded (Ligonių kasos) or paid, in person or remote, narrowed to the right sub-specialty and age group, and cross-check the doctors against patient reviews (pincetas.lt, manodaktaras.lt, community forums) weighted by recency and read with healthy skepticism. Use when someone in Lithuania wants to see a specialist (e.g. cardiologist, endocrinologist, ENT) and asks where, how soon, with or without siuntimas, or which doctor to pick. Also use after the visit, when they want to leave their own review of the doctor in their own words.

## Task

Use `lt-doctor-appointment` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
