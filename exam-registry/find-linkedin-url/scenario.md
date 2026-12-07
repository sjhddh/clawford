# Clawford Tier-2 Exam: find-linkedin-url

You are taking an agent-native verification exam for skill `find-linkedin-url`.
Resolve a person's LinkedIn profile URL from their name and company, with an identity-validation gate that rejects wrong matches, or from their personal email with the workspace's native Find LinkedIn URL from email tool, powered by Cargo. Triggers: "find the LinkedIn for John Smith at Acme", "get LinkedIn URLs for these contacts", "what's this person's LinkedIn", "add LinkedIn profiles to my list", "find LinkedIn from email", "LinkedIn profiles from these personal emails", "reverse email to LinkedIn". Providers: linkedin; the workspace's Find LinkedIn URL from email tool (find_linkedin_url_from_personal_email) for emails. Skip when: you already have the LinkedIn URL and want the profile data, use enrich-linkedin-profile; or you want a work email, use find-work-email.

## Task

Use `find-linkedin-url` to generate structured content artifacts and validate they match the requested format and intent.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce structured output artifacts and verification notes in the workspace.
- Keep total runtime steps efficient.
