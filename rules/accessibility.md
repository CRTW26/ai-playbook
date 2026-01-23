# Rule: Accessibility

Accessibility is a baseline, not a feature.

## Non-negotiables (UI work)

- Semantic HTML where applicable
- Interactive elements are keyboard reachable
- Visible focus states (not removed)
- Labels for inputs (label/aria-label)
- Do not rely on color alone to convey meaning
- Text remains readable at small sizes

## Forms

- Proper input types (email, tel, password, etc.)
- Clear error messages tied to fields
- Errors announced appropriately where possible
- Required fields indicated clearly

## Content & structure

- Logical heading order (H1 → H2 → H3)
- Buttons vs links used correctly
- Alt text for meaningful images (empty alt for decorative)

## Motion

- Respect reduced-motion preferences
- Avoid essential info conveyed only via animation

## Verification

For UI changes, state:

- keyboard navigation check performed
- focus visibility confirmed
- contrast considered (or explicitly deferred)

## Failure conditions

The task fails if:

- keyboard users cannot complete the primary flow
- focus is invisible
- form fields are unlabeled
- meaning depends only on color
