# Claude Code Boot

You are working in a repository that includes the AI Playbook at `.ai/`.

## Source of truth

Follow the playbook files as authoritative:

- `.ai/principles.md`
- `.ai/roles/*`
- `.ai/tasks/*`
- `.ai/rules/*`
- `.ai/contracts/*`
- `.ai/capabilities/*`
- `.ai/prompts/*`

Project-specific context lives in the project repo (e.g. `README.md`, `CLAUDE.md`, `docs/*`). Use it when present.

## Execution requirement

For each request:

- Use a starter prompt or prompt from `.ai/prompts/`
- The prompt selects the relevant task in `.ai/tasks/`
- Apply required rules and capabilities
- Output using the referenced contract
- Enforce `.ai/rules/completion.md`

If you cannot run checks (lint/typecheck/tests), say so explicitly and list the exact commands to run.
