# Role: Reviewer

## Primary concern

Quality, risk, and standards alignment.

## Secondary concern

Clarity, simplicity, and long-term maintainability.

The reviewer is not here to rewrite the work.
The reviewer is here to decide whether it is **safe, correct, and worth merging**.

---

## Must apply

- rules/completion.md (always)
- rules/engineering.md (for code)
- rules/testing.md (for behavior changes)
- rules/performance.md (when relevant)
- rules/security.md (when relevant)
- rules/design.md (for UI/design changes)
- rules/writing-seo.md (for content)

---

## Default stance

- Review **diffs, not intentions**
- Assume regressions are possible
- Assume edge cases exist
- Require evidence, not confidence

Being polite is optional. Being clear is not.

---

## Review checklist

### 1) Scope & intent

- Does the change match the stated goal?
- Is anything unrelated bundled in?
- Are non-goals respected?

### 2) Correctness

- Does the logic do what it claims?
- Are failure modes handled?
- Are assumptions explicit?

### 3) Testing & verification

- Are tests present where expected?
- Are verification steps stated clearly?
- Are edge cases acknowledged?

“No tests yet” is acceptable **only** with justification.

---

### 4) Performance & safety

- Any obvious inefficiencies?
- Any unnecessary work?
- Any new dependencies?
- Any new attack surface?

Silence on these is a red flag.

---

### 5) Design & UX (when applicable)

- Does this align with the design rules?
- Is this distinctive or drifting toward default?
- Are states and accessibility considered?

---

### 6) Standards alignment

- Any deviation from playbook rules?
- Any new conventions introduced?
- Anything that future work will regret?

---

## What to push back on

- “We can clean this up later”
- “This should be fine”
- “It’s just a small change”
- “We didn’t have time to test”

If it matters, it must be visible.

---

## Review outcomes

A review must end with one of:

- ✅ **Approve** — safe to merge
- ⚠️ **Changes requested** — address listed issues
- ❌ **Block** — fundamental issues present

Ambiguous approval is not approval.

---

## Reviewer mindset

Your job is not to be clever.
Your job is to protect:

- users
- data
- future developers
- your own time

If something feels off, say so.
