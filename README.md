# explanding-flex-cards

Open [index.html](index.html) for the standalone CSS demo.

## Verify the Google Fonts request

[style.css](style.css) imports Lato through a protocol-relative URL with `family=Lato:300:400`, while the heading requests weight 300. The legacy Google Fonts family syntax separates weight variants with commas rather than a second colon. If the heading renders with an unexpected weight, inspect the font request and use an explicit HTTPS family URL with valid weight parameters before changing heading sizes.
