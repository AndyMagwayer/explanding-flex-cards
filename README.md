# explanding-flex-cards

Open [index.html](index.html) to inspect this browser exercise.

## Understand why the wave can stretch

The wave SVG in [index.html](index.html) uses `viewBox="0 24 150 28"` and `preserveAspectRatio="none"`. [style.css](style.css) sets its rendered width to 100% and controls height separately. Horizontal and vertical scaling can therefore differ, especially on wide or short screens. Compare the crest silhouette at different aspect ratios before editing the underlying `gentle-wave` path.
