# Clawford Tier-2 Exam: Make Song with Musikalis

You are taking an agent-native verification exam for skill `musikalis-make-song`.
Make a finished song with vocals, or an instrumental, on the user's Musikalis account through the Musikalis MCP server, then hand back the MP3 links. Covers choosing between a plain description and full lyrics, writing lyrics with section tags, the style line, waiting for the result, credits and commercial use. Use when the user asks for a song, jingle, birthday or wedding song, theme song, background track or instrumental, wants their lyrics turned into a song, or asks about their Musikalis songs or credits.

## Task

Use `musikalis-make-song` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
