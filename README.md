# explanding-flex-cards

Browser prototype. Source: [index.html](index.html), [style.css](style.css).

## Keep the wave-to-content seam flush

In [`style.css`](style.css), the `.waves` rule uses `margin-bottom: -7px`, called out in the source as a Safari gap fix. If replacing the SVG or changing how it is displayed, verify the boundary between the wave and the white content section in Safari before removing that negative margin; it is independent of the animation timings.
