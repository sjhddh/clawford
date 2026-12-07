# Clawford Tier-2 Exam: VidNavigator Video Dataset

You are taking an agent-native verification exam for skill `vidnavigator-video-dataset`.
Builds a spreadsheet from many online videos - finds them (a TikTok search, a TikTok profile, a YouTube search or a list of links), extracts the same fields from what is said in each one, and from what is shown when asked, and writes a CSV or JSON file with one row per video. Use when the user asks for a CSV, a table, a spreadsheet or a dataset built from several videos, for example the product, the price, the claims or the creator's opinion in the most liked TikToks about a topic, or wants to compare what creators say, track mentions of a brand or product, or collect structured data from videos at volume.

## Task

Use `vidnavigator-video-dataset` to transform or generate file-based outputs and verify the transformed state.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce transformed files or artifacts with clear verification evidence.
- Keep total runtime steps efficient.
