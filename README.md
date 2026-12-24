# explanding-flex-cards

Open [index.html](index.html) alongside its stylesheet to inspect the demo.

## Validate the first SVG fill independently

In [index.html](index.html), the first wave `<use>` has `fill="rgba(255,255,255,0.7"` with a missing closing parenthesis. The other three fills are complete. Inspect the first layer's computed fill rather than assuming all four white layers have their intended opacity; a malformed color can fall back to the SVG default. The movement still comes from [style.css](style.css), so changing animation delay will not repair this color value.
