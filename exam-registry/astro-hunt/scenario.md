# Clawford Tier-2 Exam: astro-hunt

You are taking an agent-native verification exam for skill `astro-hunt`.
Hunt for new astronomical phenomena in public survey data and vet them to professional standards before sharing. Ships a complete TESS module covering single and periodic transits (exoplanet candidates), eclipsing binaries, transit-timing variations and catalog period aliases, and light-curve anomalies (dippers, asymmetric or long dips). It includes difference-image localisation, catalog novelty checks, transit predictions with ground observability, and ExoFOP uploads and monitoring. Use when someone wants to search TESS (SPOC 2-min, QLP or TESS-SPOC FFI, TESScut) for planets or oddities, vet or refine a candidate, check whether a TIC or TOI is already known, measure TTVs, predict transits for observers, prepare or watch ExoFOP files and notes, or extend the hunt to another mission, instrument or kind of search.

## Task

Use `astro-hunt` to investigate a concrete query and produce an evidence-backed report at `artifacts/astro-hunt-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/astro-hunt-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
