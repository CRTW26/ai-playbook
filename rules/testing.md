# Rule: Testing

Testing is part of correctness, not a nice-to-have.

## Default expectation

Every meaningful change must be:

- tested automatically, or
- explicitly verified manually

The absence of tests must be justified.

## Automated tests

When automated tests exist:

- Add or update tests alongside the change
- Prefer co-located tests
- Avoid brittle or over-mocked tests
- Cover edge cases, not just the happy path

When adding new logic:

- Test the decision points
- Test failure modes
- Test boundary conditions where practical

## Manual verification

When automated tests do not exist or are impractical:

- Perform structured manual testing
- State exactly what was tested
- Prefer repeatable steps

Manual testing is insufficient if it is:

- implicit
- vague
- limited to “it works for me”

## Regressions

Any change with regression risk must:

- add coverage, or
- explain why coverage is not feasible

## Failure conditions

The task fails if:

- No testing or verification is mentioned
- Verification is implied but not described
- Known edge cases are ignored without comment
