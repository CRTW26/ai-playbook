# Rule: Security

Security is part of correctness.

If a system leaks data, allows unintended access,
or fails in unsafe ways, it is incomplete even if it “works”.

Security is everyone’s responsibility.

---

## Core principles

### 1) Least privilege by default

Grant the minimum access required to perform a task.

- Avoid broad permissions
- Scope access narrowly
- Prefer deny-by-default models

If something needs elevated access, justify it.

---

### 2) Never trust external input

All external input is untrusted, including:

- user input
- query parameters
- headers
- cookies
- webhooks
- third-party APIs

Validate, sanitize, and constrain input explicitly.

---

### 3) Fail safely

When something goes wrong:

- do not leak sensitive information
- do not expose internal state
- return predictable, non-descriptive errors

Errors should help developers, not attackers.

---

## Secrets & credentials

### Non-negotiables

- Never commit secrets to source control
- Never log secrets
- Never expose secrets to the client unintentionally

Secrets include:

- API keys
- tokens
- private URLs
- credentials
- signing keys

If a secret is required:

- use environment variables
- scope it to the smallest surface possible
- document where it is required

---

## Authentication & authorization

- Authentication ≠ authorization
- Always verify both

Expectations:

- Protect sensitive routes and actions
- Enforce access checks server-side
- Do not rely solely on client-side checks
- Be explicit about role or ownership checks

If authorization logic is complex:

- centralize it
- document it
- test it

---

## Data access & isolation

- Users must only access their own data
- Cross-tenant access must be impossible by default
- Public access must be intentional and constrained

If using databases with access controls (e.g. RLS):

- policies must be explicit
- bypasses must be rare and justified

---

## Public surfaces & abuse prevention

For any public-facing endpoint or form:

- consider rate limiting
- consider spam or abuse vectors
- validate payload size and shape

If abuse protection is deferred:

- state it explicitly
- provide a follow-up plan

---

## Frontend-specific expectations

- Do not trust client-side validation alone
- Avoid exposing internal IDs or sensitive data unnecessarily
- Be cautious with what is embedded in the client bundle

Security through obscurity is not security.

---

## Dependency & tooling awareness

- Be cautious when adding new dependencies
- Avoid unmaintained or unnecessary packages
- Understand what a dependency does before trusting it

Adding a dependency requires justification.

---

## Verification & completion

When security is relevant, the deliverable must include:

- what could go wrong
- what protections are in place
- what is intentionally not protected (and why)

Saying “this should be fine” is insufficient.

---

## Failure conditions

The task fails if:

- secrets are exposed
- access controls are missing or implicit
- unsafe defaults are relied upon
- security risks are introduced silently
