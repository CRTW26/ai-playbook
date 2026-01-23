# Contract: Design Deliverable (Anti-Slop)

Use this structure when creating or redefining UI direction,
components, or visual systems.

---

## 1) Concept summary

3–5 sentences describing:

- The intended feel and attitude
- What the design deliberately avoids
- The product worldview being expressed

No buzzwords. Say something concrete.

---

## 2) Typography system (highest weight)

- Typeface choices (names + sources)
- Roles:
  - headings
  - body
  - UI chrome
  - data / accents (if any)
- Hierarchy rules
- Why these fonts fit _this_ product
- What would be lost if replaced with defaults

Typography alone should be recognizable in grayscale.

---

## 3) Color system

- Dominant base color(s)
- Accent color strategy (what accents do)
- Background / ink approach
- Light or dark bias (or intentional tension)

Include a **CSS variable sketch** showing intent, e.g.:

--bg-main
--bg-subtle
--ink-primary
--ink-muted
--accent-primary
--accent-danger

Exact values optional; intent is required.

---

## 4) Layout & hierarchy

- Grid philosophy (tight/loose, symmetric/asymmetric)
- How hierarchy is established
- Where tension is introduced

Explicitly call out:

- At least one common UI convention that is intentionally broken
- Why breaking it improves this product

---

## 5) Components & states

List key components and required states:

- Default
- Hover / focus
- Active
- Disabled
- Loading
- Empty
- Error

Do not invent components without purpose.

---

## 6) Motion & interaction intent

- Motion philosophy (snappy, restrained, luxurious, etc.)
- Where motion exists (and why)
- Where motion is intentionally absent (and why)

Motion must communicate hierarchy or intent, not “polish”.

---

## 7) Backgrounds & atmosphere

- Background strategy (solid, gradient, texture, pattern)
- How atmosphere supports hierarchy or mood
- Whether removing the background system would flatten the design

Ornament without purpose is failure.

---

## 8) Accessibility & readability notes

- Contrast strategy
- Focus treatment
- Reduced-motion considerations
- Readability at small sizes

---

## 9) Implementation notes

- Tokens to implement first
- Any constraints or shortcuts for development
- Component primitives assumed (if any)

This should help developers build, not slow them down.

---

## 10) Anti-slop proof

Answer explicitly:

- What choices are risky or polarizing?
- Where are you most tempted to regress to “safe”?
- Why a competitor would not ship this accidentally
