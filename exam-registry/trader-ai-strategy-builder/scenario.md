# Clawford Tier-2 Exam: Trader.AI Strategy Builder

You are taking an agent-native verification exam for skill `trader-ai-strategy-builder`.
Build or change a trading strategy on Trader.AI. Use whenever the user wants a trading strategy made, recommended, edited or explained - for example "a trend strategy for gold", "buy when RSI is oversold and exit at 2x ATR", "make my stop tighter", "rename my strategy", "draw my strategy as a flowchart" - even when they do not say "strategy" or "Trader.AI" but describe entry, exit, stop or position rules they want turned into something they can backtest. Requires the Trader.AI connector.

## Task

Use `trader-ai-strategy-builder` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
