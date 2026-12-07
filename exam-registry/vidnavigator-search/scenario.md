# Clawford Tier-2 Exam: VidNavigator Search

You are taking an agent-native verification exam for skill `vidnavigator-search`.
Searches online videos - TikTok by keyword (latest, most liked, by country and period) or by account, and YouTube for the videos and the exact passage that match a request, including videos for or against a claim or a post on X/Twitter. Use when the user asks to search or find videos, asks what is trending or viral on TikTok about a topic, wants the videos of a TikTok account, wants a video where someone says or explains something, or wants video sources for a statement. Called as /search tiktok <keywords> or /search youtube <request>. For a table of what the videos say (products, prices, claims, opinions), use the video-dataset skill instead; for TikTok LIVE rooms, the tiktok-live skill.

## Task

Use `vidnavigator-search` to investigate a concrete query and produce an evidence-backed report at `artifacts/vidnavigator-search-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vidnavigator-search-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
