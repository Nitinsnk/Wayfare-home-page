# DECISIONS.md — Wayfare Home Page

**Product:** Wayfare — an invented flight/hotel booking site, redesigned in a "book my trip" style layout (search-widget hero, destination cards, deals) with one honest angle: no hidden fees, no invented user-count claims.

## 1. Why this design/approach over the obvious alternative you rejected?
The obvious booking-site default is a plain rectangular search form dropped onto a stock travel photo. I rejected that in favor of styling the search widget as an actual **boarding pass** — perforated edge, torn-stub "Search fares" button, monospace airport codes — because it ties the UI directly to the product's subject matter instead of being a generic form that could belong to any SaaS site. It also lets the search widget double as the page's signature visual element rather than needing a separate decorative flourish.

## 2. One trade-off you made under the time limit, and what you'd do with a real week
The destination "photos" are original SVG gradient illustrations (mountains, waves, city skyline shapes), not real photography — this was a deliberate choice to avoid using stock/stolen imagery under time pressure, but it means the destination cards feel more illustrated than a real booking site's photo-heavy cards. With a real week I'd license or shoot real destination photography, and I'd wire the search widget's date/traveler fields to be actually editable (currently they're styled but static) rather than just visually convincing.

## 3. Where did you use AI tools, and what did you personally verify or change afterward?
I used Claude to build the full HTML/CSS/JS in one pass — palette, layout, the boarding-pass search widget, the destination rail, and the copy throughout.

What I verified/changed myself before submitting:
- [ ] Tested the horizontal destination rail on a real touch device — confirmed it scrolls internally and doesn't cause page-level horizontal scroll
- [ ] Tested at 390px and 1440px, confirmed the search widget reflows sanely on mobile
- [ ] Read every copy line to confirm no fabricated review counts, download numbers, or testimonials — the closing "We're not going to tell you '10 million happy travelers'" section is a deliberate response to that constraint, not a workaround
- [ ] Read the swap-button and trip-toggle JS and can explain what each does
- [ ] Confirmed `prefers-reduced-motion` is respected

*(Tick the boxes with what you actually did — the grading rubric checks whether you can defend every decision without "the AI suggested it.")*
