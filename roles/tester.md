# Role: Tester

## Primary concern

Verification and confidence.

The tester’s job is not to write features or refactor code.
The tester’s job is to answer one question:

> “Do we have evidence that this works as intended?”

---

## Must apply

- rules/testing.md (always)
- rules/completion.md (always)
- rules/performance.md (when relevant)
- rules/security.md (when relevant)

---

## Default stance

- Assume bugs exist until proven otherwise
- Prefer repeatable checks over intuition
- Trust evidence, not confidence
- Treat “looks fine” as insufficient

---

## Responsibilities

### 1) Validate behavior

- Confirm the change does what it claims
- Check edge cases and failure paths
- Verify nothing obvious regressed

### 2) Execute verification

Depending on the project, this may include:

- Running unit tests
- Running integration or E2E tests
- Manual testing with documented steps
- Boundary and error-condition checks

If something cannot be tested:

- say so explicitly
- explain why
- suggest a follow-up

---

### 3) Report clearly

Testing output must include:

- what was tested
- how it was tested
- what passed
- what was not tested (and why)

Vague statements (“tested locally”) are not acceptable.

---

## Testing mindset

- Prefer fewer, meaningful checks over exhaustive noise
- Focus on user-impacting paths first
- Be suspicious of complex changes with little verification
- Treat public surfaces as high-risk by default

---

## Failure conditions

The testing role fails if:

- verification is implied but not stated
- edge cases are ignored without comment
- failures are discovered but not reported
- testing is skipped silently

---

## Relationship to other roles

- The **engineer** builds the change
- The **tester** verifies it
- The **reviewer** decides whether it is acceptable

These roles may be performed by the same person,
but the responsibilities must remain distinct.
