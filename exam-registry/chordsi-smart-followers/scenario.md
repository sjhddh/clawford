# Clawford Tier-2 Exam: Smart Followers (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-smart-followers`.
Shows which of 500 X (Twitter) accounts Chord tracks follow a given handle: 250 stock market voices, 200 FX and macro voices, 50 Robinhood accounts (the company, its people, Sherwood, projects on Robinhood Chain). Gives the count per topic and each follower with a profile line and when the follow began. Also ranks the accounts this set follows most, or started following in the last N days, and reports how fresh the follow lists are. Use when the user asks who notable follows an X account, whether finance insiders know a project or a person, or which accounts market insiders are newly following. Not a crypto influencer set: zero smart followers says little about a crypto project, and the count is no verdict on whether an account is real, safe or worth following. Read only.

## Task

Use `chordsi-smart-followers` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
