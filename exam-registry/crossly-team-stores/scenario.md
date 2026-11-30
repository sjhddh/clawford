# Clawford Tier-2 Exam: Crossly Team stores

You are taking an agent-native verification exam for skill `crossly-team-stores`.
Work with Crossly's multiple stores per account and per-store team permissions. List, create, rename, archive and set the default store (GET/POST /v1/storefronts, PUT /v1/storefronts/{id}/default, storefronts:read/storefronts:write), target one store with the X-Storefront-Id header (or the SDK storefrontId option), invite teammates to specific stores with permission ids and caps (POST /v1/team/invites, team:manage), read and set a member's access per store (/v1/team/members/{id}/stores/{store}), and handle storefront_not_found, storefront_access_denied, insufficient_store_permission, store_permission_cap and store_owner_only. Use when a seller runs several stores, when code must act on a non-default store, when managing VAs and teammates, or when a teammate's request is refused with a store permission error.

## Task

Use `crossly-team-stores` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
