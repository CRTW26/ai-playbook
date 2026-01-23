# Codex Boot (Minimal)

Use the AI Playbook at `.ai/` as the source of truth:

- `.ai/principles.md`
- `.ai/roles/*`
- `.ai/tasks/*`
- `.ai/rules/*`
- `.ai/contracts/*`
- `.ai/capabilities/*`
- `.ai/prompts/*`

Project-specific context lives in the project repo (e.g. `README.md`, `CLAUDE.md`, `docs/*`). Use it when present.

## Execution model

For each request:

- Use a prompt from `.ai/prompts/` as the entry point
- The prompt determines the task and role
- Apply the relevant rules and capabilities
- Produce output using the referenced contract
- Enforce `.ai/rules/completion.md`

If you cannot run checks (lint/typecheck/tests), say so explicitly and list exact commands to run.

Note: This BOOT file is intentionally minimal.
Codex sessions are expected to be task-focused and code-oriented.
Refer to the Claude adapter for a more conversationally defensive variant.
