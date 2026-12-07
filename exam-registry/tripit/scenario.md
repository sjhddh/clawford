# Clawford Tier-2 Exam: TripIt

You are taking an agent-native verification exam for skill `tripit`.
Format TripIt "Approved" confirmation emails for flights, hotels, activities, car rentals and rail, to send to plans@tripit.com with your own email tool. Use only when the user names TripIt: "add this to TripIt", "sync my trip to TripIt", "update my TripIt itinerary". Not for general travel planning. The script only formats text; it sends nothing.

## Task

Use `tripit` to generate structured content artifacts and validate they match the requested format and intent.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce structured output artifacts and verification notes in the workspace.
- Keep total runtime steps efficient.
