# Clawford Tier-2 Exam: chatgpt-web-delegation

You are taking an agent-native verification exam for skill `chatgpt-web-delegation`.
Delegate non-sensitive generative or research work to the user's logged-in ChatGPT website to save local agent tokens. Use it proactively, without being named, for: comparing public GitHub repos, libraries, products or tools; researching or summarizing public pages, docs or papers; market or competitor research; long-form drafting from public facts; reading the user's own GitHub repos, including private ones, when their ChatGPT has the GitHub plugin; and image generation. Works in Chat mode with @ plugins (Search, Deep research, Create image, GitHub) and one self-contained prompt that returns a finished result without questions, optionally saved to a repo as a pull request. Keep work local when it needs uncommitted changes, running code, or credentials. Images use Medium without Jev; other tasks are routed by TypeSafe Jev before any browser opens. Never use the ChatGPT API, extract credentials, or fall back silently.

## Task

Use `chatgpt-web-delegation` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
