# order-summary-component

An order summary card for a music subscription, with the plan row, payment button and cancel link.

## What it does

A card with a hero illustration, the heading "Order Summary", copy about listening on any device, and a plan row holding the music icon, "Annual Plan / $59.99/year" and a Change link. Below it sit a "Proceed to Payment" button and a "Cancel Order" link. The page uses the desktop background pattern and switches to the mobile pattern under 450px, where the card becomes 90% of the width.

The plan, payment and cancel elements have ids (`change-plan`, `pay`, `cancel`) but the repository has no JavaScript, so they do nothing yet.

## Files

- `index.html` — the card markup
- `style.css` — layout, background pattern and the mobile breakpoint
- `images/` — hero illustration, music icon and the desktop and mobile background patterns

## Tech

HTML and CSS: flexbox, background images and one media query. No JavaScript.

## Run it

Open `index.html`, or use the live version:
https://abdalsalam26.github.io/order-summary-component/

## Author

Mohamed Ahmed Abdelsalam Esmail — computer science student at Zagazig University, Egypt.
