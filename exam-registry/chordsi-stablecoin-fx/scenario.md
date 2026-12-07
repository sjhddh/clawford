# Clawford Tier-2 Exam: Stablecoin FX (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-stablecoin-fx`.
Reads Circle StableFX on Arc, the quote desk where euro, peso and other stablecoins trade against USDC: per pair the last rate and its inverse, the volume-weighted average, volume, number of takers and makers, how far the last fill sits from the average, the low and high of recent fills and which way takers traded, then the latest fills with amounts, settle time and explorer links. Pairs seen so far: EURC/USDC (daily), MXNB/USDC (Mexican peso), AUDF/USDC and GBPA/USDC (rare). Covers Arc only. Use when the user asks "what is the EURC rate", "euro stablecoin price on Arc", "StableFX volume", "latest USDC to EURC fills", "how many pesos for a dollar on Arc". Not for DEX pools, other chains, live quotes or an official FX reference rate (the API has none). Read only; never signs or moves funds.

## Task

Use `chordsi-stablecoin-fx` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
