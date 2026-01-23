# Rule: Completion

A task is **not complete** unless all applicable items below are satisfied.

## Required (default)

- Lint passes
- Typecheck passes
- Tests pass
  (or are explicitly documented as N/A with justification)
- Verification steps are stated (commands and/or manual checks)
- Risks / follow-ups / known gaps are listed

## For code changes

- Changes are scoped and explained
- No silent breaking changes
- Errors are handled appropriately
- No secrets introduced
- Performance implications are considered when relevant

## For UI changes

- States are covered: loading / empty / error / disabled (as applicable)
- Accessibility basics are checked (keyboard, focus, contrast)
- Visual changes are shown (screenshots, notes, or description)

## If a requirement is skipped

It must be:

- explicitly called out
- justified
- recorded as follow-up work

Silent omission is failure.
