# explanding-flex-cards

## Reuse the center helper only where needed

[index.html](index.html) shares the `.flex` helper between the inner hero and the content below it. If only one block needs a different horizontal or vertical alignment, scope the override to that section. Changing the shared class affects both.
