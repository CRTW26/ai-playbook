# AI Playbook

This repository defines **how work is done**, not which tool does it.

It encodes standards, expectations, and quality bars so that work is:

- consistent
- reviewable
- tool-independent
- harder to regress over time

---

## What this repo contains

- **Principles**
  The underlying philosophy that applies everywhere.

- **Rules**
  Non-negotiable constraints (completion, testing, performance, security, accessibility, design).

- **Roles**
  Clear modes of responsibility (engineer, tester, reviewer, designer, SEO).

- **Contracts**
  Explicit output shapes that make work reviewable.

- **Capabilities**
  Opt-in domain lenses (e.g. React, design anti-slop, SEO content).

- **Adapters**
  Thin, tool-specific entry points (Claude Code, Codex, etc.)
  Adapters reference the playbook; they do not duplicate it.

---

## What this repo is _not_

- ❌ A prompt collection
- ❌ A framework tutorial
- ❌ A place for project-specific rules
- ❌ A dumping ground for “maybe useful later” ideas

If something is not broadly reusable, it does not belong here.

---

## How this repo is intended to be used

This repository is designed to be:

- **Tool-agnostic**
  Claude, Codex, Cursor, OpenCode, or future tools.

- **Shared across projects**
  Typically mounted as a git submodule at `.ai/`.

- **Read-only by default**
  Consuming projects should not modify it directly.

Typical flow:

1. Mount the playbook in a project
2. Provide project context in the project repo (e.g. `docs/ai-context.md`)
3. Start a session using the relevant adapter (Claude / Codex)
4. Select a role + task
5. Produce output using the relevant contract
6. Enforce completion and review rules

---

## Project-specific context

Project-specific information **does not live here**.

Examples of project context:

- tech stack
- commands
- architecture
- domain language
- constraints and trade-offs

That information belongs in the consuming repository (e.g. `docs/ai-context.md`, `README.md`, `CLAUDE.md`).

The playbook will reference project context when present.

---

## When to change this playbook

This repository should change **slowly**.

Add or modify content only when:

- the same failure occurs repeatedly across projects, or
- a rule or role has proven insufficient in real use

Do **not** change the playbook to solve a one-off problem.

Standards are valuable because they are stable.

---

## Versioning philosophy

- Treat this repo like infrastructure
- Prefer infrequent, deliberate updates
- Tag meaningful versions (e.g. `v1.0.0`)
- Avoid churn

If in doubt: use it first, then change it later.

---

## Guiding principle

> The playbook exists to reduce decision fatigue, not create more of it.

If using it feels heavy, something is wrong.
