# Gordon Electrical — Existing Site Teardown (redesign reference)

## Current stack
Squarespace. Poppins throughout, square corners (0px radius), white background,
Elfsight Google-reviews widget, Squarespace native forms + reCAPTCHA, Meta pixel.

## Palette
| Role | Hex | Source |
|---|---|---|
| Brand blue (true) | `#007BC1` | sampled from logo |
| Black | `#000000` | logo wordmark |
| Button blue (current site) | `#235FC7` | live CSS — drifts from the logo |
| Link / accent | `#006DFF` | live CSS |
| Background | `#FFFFFF` | live CSS |
| Input background | `#FAFAFA` | live CSS |

**Recommendation:** unify on `#007BC1` from the logo. The current site uses three
different blues that don't match the mark.

## Type scale (current)
h1 66.4px · h2 46.24px · body 36.16px (body is oversized — reset on rebuild)

## Page inventory (10 pages + 45 blog posts)
`/home` `/about` `/residental`* `/commercial` `/lighting` `/general-eletrical`*
`/smoke-alarms` `/shop-fitouts` `/commercial-property` `/contact-us`
*typos in the live URLs — fix and 301 on rebuild.

## Homepage section order (current)
1. Hero image + "Local Bayside Electrician" / Welcome to Gordon Electrical
2. Scrolling marquee — "Welcome to Gordon Electrical"
3. "Want a FREE quote?" form — name, email, phone, suburb, how-did-you-hear, notes
4. Reviews — 5.0, 219 reviews, Elfsight Google widget
5. Marquee — "GORDON ELECTRICAL - YOUR TRUSTED LOCAL ELECTRICIAN"
6. "Your Trusted Partner for Fast & Reliable Electrical Solutions" + why-choose-us
7. "Professional Electrical Services in Redlands"
8. "Expertise You Can Trust"

## What to keep
- The IA — two parents (Residential / Commercial) over five service pages works
- The quote form and its "How did you hear of us?" field
- The review count front and centre
- The real job photo library

## What to fix
- Copy is SEO-padded AI filler across every page — rewrite in plain trade language
- Body text at 36px is far too large
- Three competing blues — consolidate to the logo blue
- Two typo'd URLs
- Factual errors in copy: "Gladstone" on the smoke alarms page, "without Slack on
  quality" on commercial property
- Marquees used twice on the homepage — dated
- No pricing signal, no service-area map, no team photos, no accreditation badges
- EV/Tesla charging and ceiling fans are done in practice but not sold anywhere

## Strongest raw material for the rebuild
219 five-star Google reviews. The recurring, specific praise — on time or early,
honest quotes well under retail, meticulous, always cleans up — is far better
copy than anything currently on the site. Pull hero lines straight from them.
