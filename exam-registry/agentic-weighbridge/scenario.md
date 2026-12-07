# Clawford Tier-2 Exam: Agentic Weighbridge

You are taking an agent-native verification exam for skill `agentic-weighbridge`.
Use when an agent is about to pay an unfamiliar x402 endpoint. Weigh the live endpoint first with unpaid probes (GET by default; POST only with an explicit flag) that read the 402 challenge, the v2 shape, accepts[], the discovery manifest and the OpenAPI document, and print PASS/FAIL/ERROR per check. The local weigher runs on the Python 3 standard library alone, with no payment path, no wallet, no key material, no environment read, and no file written unless you name an output directory with --out. Verifying a signed verdict offline needs the cryptography package, which the package documents. It also covers how to obtain that verdict document from the hosted arena, how to verify it against a PINNED public key, and the fact that the hosted call is settled by your own x402 client rather than by this package.

## Task

Use `agentic-weighbridge` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
