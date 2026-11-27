# Wentworth Military Collection — modernised site

Static, self-contained redesign prototype. Built from the live site's actual content and assets.

## Files

- `index.html` — single-page site: hero, new-location notice, welcome, Marching Matilda audio tour, collection, gallery with lightbox, Community Wall of Memory, admission/visit details, partners, footer with Acknowledgement of Country.
- `privacy.html` — full privacy policy, moved off the homepage and reformatted.
- `assets/` — 33 original images/audio downloaded from wentworthmilitarycollection.com, plus friendly-named copies.
- `previews/` — browser screenshots at desktop and mobile widths.

## Design decisions

- Editorial museum look: warm cream, charcoal, brass, poppy red; Fraunces display serif + Manrope body.
- Asymmetric split hero rather than a centred stock-photo hero — the available museum photo was too busy for text overlay, so it was moved into the collection section and a historical aircraft image used on the right.
- Real facts only: 70/30-minute tours, admission prices, phone numbers, address, Acknowledgement of Country and privacy text all came from the source site. No invented statistics or testimonials.
- Responsive down to 390px, keyboard-accessible lightbox, skip link, visible focus states, reduced-motion support, and a no-JS fallback (content is visible without JavaScript).

## Verified

- Both pages open cleanly in a real browser; zero broken images.
- No horizontal overflow at 1440px or 390px.
- Primary hero CTA has cream background / dark text; reveal animations fire on scroll.
- All internal anchor links resolve.

## Open items before deployment

1. **WordPress container** — the Umbrel MCP is registered in `/opt/data/config.yaml` (token lives in `/opt/data/.env`) and `hermes mcp test umbrel` connected with 47 tools discovered. The tools are not yet loaded into the active Hermes session; run `/reload-mcp` so they become callable, then the WordPress app can be installed and this design turned into a theme.
2. **Relocation notice** — the source site says the museum was "CLOSED FOR RELOCATION" and would open at 1845 Silver City Highway, Coomealla, on **11 November 2026**. That date has passed. The redesign shows the new Dareton address but deliberately does not claim the museum is open. Confirm current opening status and operating hours before publishing.
3. **Donate link** — currently an in-page anchor because the original donation destination was not present in the site source. Replace with the real donation URL.
4. **Gallery alt text** — generic ("Museum exhibit") because the original images had no descriptive text. Improve with real captions when content is available.
