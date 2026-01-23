# Capability: React Best Practices

Apply this capability when working with React or Next.js code.

This is a **thinking lens**, not a checklist.
If something here feels restrictive, that friction is intentional.

---

## Mental model

Prefer:

- server-first execution
- simple data flow
- minimal client-side state

Assume every extra render, effect, or dependency has a cost.

---

## Server vs client boundaries

Prefer server components by default.

Client components must justify:

- why browser APIs, hooks, or interactivity are required
- why the logic cannot live on the server

Avoid pushing logic to the client out of habit.
Shipping less JavaScript is a feature.

---

## Data & rendering

- Fetch data as close to the source as possible
- Avoid client-side waterfalls
- Do not mirror server data into client state without reason
- Prefer derived values over duplicated state

If data can be static or cached, make it so.

---

## `useEffect` discipline

`useEffect` is frequently overused.

Avoid `useEffect` for:

- initial data fetching when server components or loaders are available
- syncing props into state
- computing derived values
- imperative glue that could be expressed declaratively

Use `useEffect` only when:

- interacting with browser-only APIs
- synchronizing with truly external systems
- responding to user-driven changes that cannot be handled declaratively

When `useEffect` is used, state explicitly:

- why it is required
- what triggers it
- what would break if it were removed

If you cannot explain this clearly, the effect is probably unnecessary.

---

## State duplication

Avoid duplicating state across:

- server and client
- props and local state
- multiple stores or contexts

There must be a single source of truth.

Derived state should not be stored.

---

## `useMemo` & `useCallback` usage

`useMemo` and `useCallback` are **performance tools**, not defaults.

Avoid using them:

- preemptively
- “because React re-renders”
- to mask poor data flow or component boundaries

Use them only when:

- a computation is meaningfully expensive _and_ runs often
- a stable reference is required to prevent downstream effects
  (e.g. dependency arrays, memoized children)

When used, state explicitly:

- what cost is being avoided
- what breaks if the memoization is removed

If removal does not cause a measurable or logical problem,
the memoization is unnecessary.

Readability is more important than micro-optimisation.

---

## Components

- Keep components small and purposeful
- Avoid “god components”
- Prefer composition over configuration
- Be explicit about boundaries and responsibilities

If a component does many things, split it.

---

## Dependency discipline

Adding a dependency requires justification.

Before adding a library:

- confirm it solves a real problem
- understand its runtime and bundle impact
- check maintenance and ecosystem fit

Avoid libraries that:

- duplicate platform or framework features
- add abstraction without clear value

---

## Performance alignment

React decisions directly affect perceived performance.

When rendering or state changes feel complex:

- stop and reassess the data flow
- simplify render paths
- measure before optimizing

Apply `rules/performance.md` whenever:

- rendering frequency changes
- bundle size increases
- client-side logic grows

---

## External reference

When helpful, align with:

- https://github.com/vercel-labs/agent-skills/tree/main/skills/react-best-practices

This capability complements, but does not replace, framework documentation.
