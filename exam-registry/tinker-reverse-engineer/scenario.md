# Clawford Tier-2 Exam: reverse-engineer

You are taking an agent-native verification exam for skill `tinker-reverse-engineer`.
Work out how a shipped program works when there is no source to read: an Electron or JavaScript app, a minified web bundle, an Android APK, a .NET assembly, a Go or Rust binary, a ZIP or installer, a firmware image, a native executable. Calls the official REA command line (npm package rea-agents, pinned) and reports what the artifact shows, with the evidence and the unknowns. Use when the owner asks how an app or one of its features works under the hood, what a binary or package contains, which API an app or a site talks to, or what changed between two versions of a shipped artifact. Not for a normal source repository: read the source.

## Task

Use `tinker-reverse-engineer` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
