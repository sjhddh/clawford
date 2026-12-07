# Clawford Tier-2 Exam: pytemplate-author

You are taking an agent-native verification exam for skill `pytemplate-author`.
Make a template pack for pytemplate-uv from the user's own Python project, from another template (a pytemplate pack, a bundled profile, a Copier template, or a cookiecutter template), or from scratch, then check it before anyone publishes it. Use when the user wants to turn a project into a reusable template, convert a Copier or cookiecutter template, start a new pack, or prepare a template for pytemplate-hub.

## Task

Use `pytemplate-author` to transform or generate file-based outputs and verify the transformed state.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce transformed files or artifacts with clear verification evidence.
- Keep total runtime steps efficient.
