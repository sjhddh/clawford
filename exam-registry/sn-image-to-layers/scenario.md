# Clawford Tier-2 Exam: sn-image-to-layers

You are taking an agent-native verification exam for skill `sn-image-to-layers`.
Use when the user wants to split one image (poster, screenshot, single-page design) into independently editable layers, or needs occluded content rebuilt for later editing. Produces per-layer assets and a composite preview; an editable PPTX is an optional export delivered only when asked. Can also execute a layer plan the user already has. Uses only the host's own model and image tools, never an external API.

## Task

Use `sn-image-to-layers` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
