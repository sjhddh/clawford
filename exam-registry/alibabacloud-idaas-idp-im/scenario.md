# Clawford Tier-2 Exam: alibabacloud-idaas-idp-im

You are taking an agent-native verification exam for skill `alibabacloud-idaas-idp-im`.
IDaaS administrator-side assistant for onboarding identity providers (IDPs) in both directions - inbound (pull, syncing DingTalk / WeCom / Feishu (Lark) contacts into IDaaS) and outbound (push, IDaaS organizations/accounts into their address books). Use whenever the user mentions configuring an IDP, binding DingTalk/WeCom/Feishu as an identity source, syncing the address book into IDaaS, pushing IDaaS accounts to these platforms, enabling QR code logon, or automating IDP setup via CLI. Supported IDP types: DingTalk / WeCom / Feishu (Lark) only - OIDC, SAML, AD and LDAP are out of scope (onboarding, changing, verifying, even reading); decline and redirect to official IDaaS docs. Covers sync and authentication - per-type prerequisites (trusted domains, egress IPs), field mapping and match keys, sync deletion risks. Dual execution mode - cli (executes on the user's behalf, writes confirmed first) or manual (console steps). Credentials never pass through the conversation (never requested, echoed, or stored).

## Task

Use `alibabacloud-idaas-idp-im` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
