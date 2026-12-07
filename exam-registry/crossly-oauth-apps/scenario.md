# Clawford Tier-2 Exam: Crossly OAUTH apps

You are taking an agent-native verification exam for skill `crossly-oauth-apps`.
Build a third-party app on Crossly. Register an OAuth app for a store (POST /v1/developer/apps, clientSecret shown once), pick confidential vs public, exact-match redirect URIs, request only grantable scopes (never *, billing:write, team:*, payouts:write, funding:*, apps:*), run the Atlas authorization-code + PKCE S256 flow (issuer https://crossly.net/atlas, resource=https://crossly.net/api/v1, 8 h JWT access tokens, rotating refresh tokens, revoke), register app-owned webhooks filtered by granted scopes, link app-managed listings (POST /v1/listings/link, listings:manage, listing commands, orders:manage), set revenue share, read app health (GET /v1/developer/apps/{appId}/health) and list the app in the directory (PUT /v1/developer/apps/{appId}/listing). Use when building an integration other Crossly sellers install, debugging OAuth errors (invalid_scope, owner_only, app_not_verified), or managing an app's profile, review, earnings or sandbox.

## Task

Use `crossly-oauth-apps` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
