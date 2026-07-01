# Julia Accessories — Demo Site

A polished, image-free static demo website built by **ARO Solutions** as a paid-agency pitch for **julia accessories**, an accessories boutique in Amman, Jordan.

| Field | Value |
|---|---|
| **Business** | julia accessories |
| **Category** | Jewelry store / accessories boutique |
| **Pitch type** | `site` |
| **Build date** | 2026-07-01 |
| **Demo URL** | https://aro-software.github.io/demo-julia-accessories/ |
| **Rating** | 5.0 ★ on Google |

## Design notes
- **Image-free by design.** No photos or logo were available for this business, so the entire site is built on typography, rich CSS gradient meshes, gold/rose-gold hairlines, and hand-drawn SVG jewellery line-motifs. There are **no `<img>` tags** and nothing is hotlinked — only CDN web fonts (Google Fonts) are loaded externally.
- **Art direction:** champagne/ivory canvas · charcoal text · gold + rose-gold accents. Cormorant Garamond serif display paired with a Jost sans body, plus Amiri for tasteful Arabic accents (LTR-primary, English-first for the Amman audience).
- **Generated logotype:** a CSS/SVG "Julia" wordmark with a small rose-gold dot and a star/diamond brand mark — no stretched imagery.

## Content specifics
- **Hours:** none were provided, so no hours are invented. The site shows a graceful "Contact us for opening hours" / «تواصل لمعرفة أوقات العمل» note beside the map.
- **Primary CTA:** WhatsApp to the business number `https://wa.me/962796510216` (+962 7 9651 0216), repeated across hero, header, bespoke, and contact sections.
- **Map:** lazy-loaded Google Maps embed with a "Get Directions" button.

## Sections
Hero (logotype + tagline + WhatsApp CTA) · About (boutique story) · Collections (earrings, necklaces, bracelets, rings, watches, gifts — CSS/SVG cards, no photos) · Featured/Bespoke CSS-SVG showcase · Visit (map + contact-for-hours + directions) · Contact (WhatsApp CTA) · Footer.

## Motion & performance
IntersectionObserver scroll-reveal, staggered hero entrance, sticky condensing header, smooth-scroll nav, gentle motion on the CSS gem showcase — all `transform`/`opacity` only for 60fps. Every motion effect is wrapped in `@media (prefers-reduced-motion: reduce)`. Mobile-first (375px), tap targets ≥ 44px, no horizontal scroll, fluid `clamp()` type. Targets Lighthouse mobile ≥ 90.

## Files
- `index.html` — complete self-contained single-page site
- `assets/` — intentionally empty (no photos available)
- `README.md` — this file

---
Demo by ARO Solutions · https://aro.solutions
