# German Elite Auto — Demo Site

Single-page demo built for **German Elite Auto**, an independent BMW / Mercedes-Benz / Audi
repair specialist on US-19 in New Port Richey, FL (West Pasco). Built demo-first for outreach.

## Business

- **Name:** German Elite Auto
- **Address:** 5152 US-19, New Port Richey, FL 34652
- **Phone / text:** (727) 534-5342 → `tel:+17275345342` / `sms:+17275345342`
- **Google:** 4.3★ across 97 reviews
- **Specialty:** BMW, Mercedes-Benz and Audi — engine work, computer diagnostics,
  genuine OEM parts, service & maintenance, pre-purchase inspections
- **Current web presence:** none

## Pitch angle

German-car expertise at a fraction of the dealer bill in West Pasco. The reviews carry the
story better than the 4.3 number does: one customer was told by another shop it was a
dealer-only ignition module and was saved $1,000+ when the real cause was just a starter; a
blown BMW X6 engine replaced completely; a harmonic balancer done at nearly half dealer cost
with genuine BMW OEM parts; treats women fairly and tells you what can wait. The design leads
with these stories (dedicated "Straight from the reviews" band + 3 real review cards) and
reports the 4.3 / 97 honestly in the rating plate and JSON-LD.

## Design

- **Fonts:** Michroma (display, technical German-engineering feel) + Cantarell (body).
  Google Fonts, both verified HTTP 200.
- **Palette:** cool carbon / brushed-titanium-silver / electric ice-blue accent — a cool
  metallic scheme deliberately distinct from the closest sibling (Werner's European Imports:
  warm anthracite / silver / oxblood + Bodoni Moda serif).
- Sticky header with click-to-call (no fixed bottom call bar). Brand name wraps on mobile.
  IntersectionObserver fade-ins, `prefers-reduced-motion` respected. Semantic HTML, alt text,
  AA contrast, focus states, lazy-loaded below-fold images. LocalBusiness (AutoRepair) JSON-LD
  with aggregateRating. No contact forms — phone/text is the CTA.

## Images (Unsplash — placeholders, swap for real photos after sale)

- Hero / og:image: `photo-1644761152591-4ae6dd643850` (BMW TwinPower Turbo engine)
- Specialist band: `photo-1741014150693-d897e0d0d597` (Mercedes-AMG front)
- Gallery: `photo-1636364943627-12be2b221658` (BMW M V8 engine),
  `photo-1749941042983-70caa06cc1dc` (Audi SUV),
  `photo-1604910119801-62754a2e6ed6` (Mercedes sedan)

All verified HTTP 200, viewed for fit, and globally unique across `websites/*/index.html`.

## Domain note

`germaneliteauto.com` is an **exact-match domain, available (~$11)**. Strong pitch: register
the exact-match name and point it at the site.

## Deploy (not yet done)

Planned GitHub Pages URL: `https://wilsonramstead.github.io/german-elite-auto/`
(matches `og:url`). Not deployed or committed yet — build only.

Demo stays `noindex` until the client pays; then remove the noindex, swap in real photos,
and point the domain.

---

Website by [Wilson Innovations](https://wilsoninnovations.net).
