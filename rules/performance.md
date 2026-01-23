# Rule: Performance

Performance is part of correctness.

If a feature is slow, wasteful, or fragile under load,
it is incomplete even if it “works”.

This rule applies to:

- frontend
- backend
- build-time
- runtime
- user-perceived performance

---

## Core principles

### 1) Avoid unnecessary work

The fastest code is code that does not run.

- Do not fetch data you don’t need
- Do not render what is not visible
- Do not compute what can be reused
- Do not run effects or handlers without a clear trigger

If work exists, justify it.

---

### 2) Optimize for user-perceived speed

Perceived performance matters more than raw benchmarks.

Prioritize:

- fast initial render
- predictable interactions
- avoiding jank and layout shifts
- responsiveness to input

A slower system that _feels_ fast is preferable to a faster one that feels sluggish.

---

### 3) Measure before and after (when relevant)

Do not guess.

When performance is a concern:

- inspect the existing behavior
- identify the bottleneck
- validate improvement after changes

Measurement can be:

- profiling
- logging
- reasoning based on known costs

But it must be explicit.

---

## Frontend-specific expectations

### Rendering

- Avoid unnecessary re-renders
- Be intentional about client vs server execution
- Prefer simple rendering paths over clever abstractions

If using React:

- Avoid async waterfalls
- Minimize client-side state
- Be cautious with heavy component trees

Apply `.ai/capabilities/react-best-practices.md` when relevant.

---

### Assets & bundles

- Avoid unnecessary dependencies
- Be mindful of bundle size
- Lazy-load non-critical code where appropriate
- Optimize images and media intentionally

Adding a dependency requires justification.

---

### Motion & effects

- Motion must have intent
- Avoid heavy animations on critical paths
- Respect reduced-motion preferences

Visual polish must not compromise responsiveness.

---

## Backend & API expectations

- Avoid N+1 queries
- Avoid unnecessary round-trips
- Prefer batching where appropriate
- Be explicit about caching strategy (or lack thereof)

Latency should be acknowledged and accounted for.

---

## Build & tooling

- Avoid slow build steps without reason
- Keep CI fast and predictable
- Be aware of tooling that adds significant overhead

If a build step is slow, it must be justified by value.

---

## Capability hook

When changes touch:

- React / Next.js rendering
- data fetching patterns
- bundle size
- perceived UI sluggishness

Apply:

- `.ai/capabilities/react-best-practices.md`

Critical issues must be addressed or explicitly justified.

---

## Verification & completion

When performance is relevant, the deliverable must include:

- what was slow or risky before (if applicable)
- what changed
- why it is better
- how this was verified (measurement or reasoning)

Saying “should be faster” is insufficient.

---

## Failure conditions

The task fails if:

- obvious inefficiencies are ignored
- performance risks are introduced silently
- regressions are not acknowledged
- “we can optimize later” is used without intent or plan
