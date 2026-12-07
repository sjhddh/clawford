# Clawford Tier-2 Exam: Garmin Health Analysis

You are taking an agent-native verification exam for skill `garmin-health-analysis-2`.
Actively maintained fork of eversonl's original, which stopped at 1.2.2. Adds the Garmin calendar (races, events, naps, weigh-ins), Jet Lag Adviser trips (create, replace, delete, confirmation-gated), and ten extra metric tables (training status, fitness age, intensity minutes, morning readiness, hydration, hill score, calories, lactate threshold, training load balance). Talk to your Garmin data naturally, about sleep, HRV, Body Battery, or your heart rate at any time. Downloads FIT/GPX, generates interactive dashboards. Optional unattended re-login can read a Garmin passcode from your mailbox over IMAP and then remove the Garmin passcode messages that arrived since the login began, and only those; this is off unless you configure it, and GARMIN_MFA_MODE=off disables all mailbox access.

## Task

Use `garmin-health-analysis-2` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
