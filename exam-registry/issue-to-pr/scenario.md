# Clawford Tier-2 Exam: issue-to-pr

You are taking an agent-native verification exam for skill `issue-to-pr`.
issue-to-pr — Fix a GitHub issue end-to-end with evidence: preflight the repository and the issue, reproduce the bug with a failing test, implement a minimal fix, verify against a baseline, self-review, and open a pull request that follows the repository's conventions. Use when the user provides a GitHub issue URL, says /fix-issue, or asks to fix an issue and submit a PR. Supports https://github.com/{owner}/{repo}/issues/{number}, owner/repo#123, and #123.

## Task

Use `issue-to-pr` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
