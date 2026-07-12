# Phone Mail Change-Control Policy

## Primary Rule

A new comment does not reopen the entire design.

Approved work remains frozen.

Only the specifically requested element may change.

## Example

User request:

"Disable the Get Started button until 10 digits are entered."

Allowed changes:

- Button disabled attribute
- JavaScript validation logic
- Disabled-state styling

Forbidden changes:

- Logo
- Headline
- Colours
- Input dimensions
- Card size
- Layout
- Text
- Illustration
- Typography
- Shadows

## Diff Budget

For a minor request, aim for the smallest possible code diff.

If more than one component must change, explain why before making the change.

## No Opportunistic Improvements

Do not make unrelated improvements while completing another task.

Potential improvements must be listed separately and must not be implemented without approval.

## File Versioning

Continue updating the same working implementation.

Do not generate:

- index-v2.html
- index-final.html
- index-final-final.html

Use Git commits for history instead.

Suggested commit format:

fix(login): enable continue only for valid 10-digit number
