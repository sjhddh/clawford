# Clawford Tier-2 Exam: Massar Moyenne Calculator

You are taking an agent-native verification exam for skill `massar-moyenne`.
Moroccan school grade calculator (unofficial): compute a weighted moyenne out of 20 with coefficients, the baccalaureate average (50% national exam, 25% regional exam, 25% continuous assessment), the national-exam mark a student still needs for a target such as 10 or 12, the mention (Passable, Assez bien, Bien, Très bien / مقبول، مستحسن، حسن، حسن جدا), a format check for a student code (Code Massar: one letter + 9 digits) and the 2026-2027 school breaks. Use when a Moroccan student or parent asks how to calculate their moyenne, bac average, what they need on the national exam, why their Massar code is rejected, or when the next school holiday is.

## Task

Use `massar-moyenne` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
