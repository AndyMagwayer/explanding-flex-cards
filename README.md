# Wave Header Layout Study

A browser layout study with an SVG wave header and a separate content area.

**Open the demo.** Open [`index.html`](index.html) in a browser. Keep the sibling styles, scripts and assets with the page.

**What to try.** Start with the SVG markup in the entry page when adjusting the wave shape or layers.

**Project files.** [`style.css`](style.css).

## Change the wave layers

In [`style.css`](style.css), `.parallax > use` targets the repeated SVG layers; each uses the same path concept with its own timing. Check the layout on both sides of the `768px` breakpoint: the wave and the content section change height on narrow screens.
