# RECON — Morocho's Coffee Shop & Deli

## Business (verified)
- **Name:** Morocho's Coffee Shop & Deli (also listed as "Morocho's Cafe")
- **Address:** 400 Main St, City of Orange, NJ 07050
- **Phone:** (973) 414-1121
- **PIN:** 141121 (last 6 of phone)
- **Category:** Ecuadorian coffee shop and made-to-order deli / bakery / juice bar
- **Founded:** 2010 ("to remember and preserve traditional flavors from home," per their Facebook)
- **Rating:** 3.8 / 122 reviews (SOFT). Per the facts file, reviews were soft-pedaled. NO star
  counts, NO review quotes, NO rating badges appear anywhere on the page. The site leads with
  the morning ritual, fresh coffee, the namesake morocho, and the made-to-order deli instead.

### Hours (verified, used for the live Open/Closed pill — America/New_York)
- **Monday to Saturday:** 5 AM to 9 PM
- **Sunday:** 5 AM to 5 PM
- Source: Restaurantji + Yahoo Local both report Mon-Sat 5AM-9PM, Sun 5AM-5PM. Delivery
  apps (Uber Eats / Postmates) show earlier close times (7 / 7:30 PM) which reflect delivery
  cutoffs, not store hours, so the storefront hours above were used. 5 AM open is consistent
  across every source and is the backbone of the "your morning starts here" concept.

### Menu (verified from Uber Eats / Postmates / Restaurantji listings)
Real items used in copy and the signature ticket (with real listed prices where known):
- **Morocho** ($3.00) — the namesake warm corn-and-milk drink, Ecuadorian
- **Empanada de verde** ($3.00) — green plantain empanada
- **Arepa** ($3.00)
- **Tamal** ($3.25), Humitas
- **Sanduche de queso y pavo** ($4.00) — cheese & turkey
- **Caramel cappuccino** ($4.50)
- **Batidos / jugos naturales / smoothies / green juice** ($5.99-$7.99)
- **Salchipapa** ($8.00), meat plates (chuleta, lomito, pechuga a la plancha, churrasco, bowl de pollo)
- Menu sections on the real listing: Bebidas, Panaderia, Comida, Jugos-Batidos, Smoothies, Natural Juice
- Cuisine descriptors from the listing: "Juice and Smoothies, Breakfast and Brunch, Vegetarian,
  Ecuadorian, Healthy, Latin American, Coffee and Tea"

### Social
- A Facebook page exists ("Morochos café | Orange NJ", handle morochosusa). Could NOT
  independently confirm with certainty that the handle is operated by THIS exact storefront vs.
  a fan/aggregator listing, so per BUILD_RULES #8 **no social handle is shown on the site.**

### Map
- Keyless Google Maps embed (Ramos pattern), address-string form:
  `https://www.google.com/maps?q=400+Main+St,+City+of+Orange,+NJ+07050&z=16&output=embed`
- Verified the iframe src is correct in the live DOM. (Per ARSENAL §6, the Google output=embed
  iframe renders fully in a real browser even when the preview sandbox shows it blank.)

## Art direction (assigned kit, executed)
- **Palette:** espresso #6F4E37, crema #E4C9A8, dark-roast base #1A140F (plus paper #F7EFE3
  for the order ticket, a muted leaf green and gold for accents). Reads unmistakably as coffee.
- **Type:** Cabinet Grotesk (display, 700/800, with an italic swash on the hero headline) +
  Satoshi (body). Loaded from Fontshare. Pairing is bespoke to this build.
- **Mood:** morning-ritual, neighborhood deli, cozy stacked warm bands on a dark-roast ground.
- **Language:** Latino-serving (Ecuadorian). Built a **hand-authored, vetted EN/ES toggle**
  (NOT machine translation). `<html lang>` flips en/es with the toggle; default en. Every
  visible string has a Spanish counterpart, including the live status pill ("Abierto ahora
  hasta 9 PM") and the hours list (Lunes/Domingo). Spanish menu names are woven through both modes.
- **Demographic fit:** hero + counter imagery is a real neighborhood cafe (mixed clientele,
  warm, working-counter energy), not bright hipster/white-stock specialty-coffee. Avoided the
  "looks like a spa not a [category]" failure: clearly a coffee shop + deli + panaderia.

## Signature interaction (assigned + shipped)
**"Build your breakfast" order ticket.** Tap drink + deli items and a paper receipt assembles
live, the way it's rung at the counter: quantity increments on repeat taps, line totals and a
running grand total compute, and a steam plume rises off a CSS coffee cup above the ticket once
the order is non-empty. Right-click / long-press removes one. A "Call this order in" button on
the ticket dials the shop. Verified live: 2x Morocho + empanada computed to $10.00, pressed-state
and quantity tracking correct. This is the assigned device, NOT a horizontal-scroll section.

## Arsenal pieces fired
- **Fontshare** — Cabinet Grotesk + Satoshi (agency-tier pairing, restyled per brand).
- **Marquee** technique (Magic UI family) — restyled to a warm crema strip of real menu items.
- **In-view reveal** — IntersectionObserver-driven section reveals (motion-primitives in-view technique).
- **Number/ticket assembly** — custom receipt component with steam micro-animation (signature).
- **Google Maps keyless embed** — the Ramos pattern with a brand-tinted overlay (no CSS filter).
- **Live open/closed pill** — computed in America/New_York, 12-hour format, bilingual.

## Compliance checks (all pass)
- Real per-brand nav (brand mark + section links + persistent call CTA); mobile collapses the
  call to a 46px icon + hamburger. Verified zero horizontal overflow at 375px (scrollWidth = 375).
- Footer: name, address, phone, hours, CTA, and a brand-styled "Crafted by bysemaj.com" credit
  linking https://bysemaj.com.
- 12-hour time everywhere ("5 AM to 9 PM"); never 24-hour. Live status pill verified ("Open now
  until 9 PM").
- No em dashes in visible copy (grep-verified). No 24-hour times (grep-verified).
- 11 images, all unique (no repeat on the page), all return HTTP 200 (one initial 404 was
  swapped for photo-1442512595331). All Unsplash, distinct from sibling builds' sets.
- Mobile-first, verified at 375px and desktop. Smooth scroll, no scroll-snap, no autoplay video.
- `<html lang>` correct (en default, flips to es via the vetted toggle).

## Image IDs used (Unsplash slugs — append to used_images.json under this slug)
- photo-1521017432531-fbd92d768814 (hero, coffee at counter)
- photo-1442512595331-e89e73853f31 (morocho namesake card)
- photo-1559925393-8be0ec4767c8 (ritual, milk pour)
- photo-1601050690597-df0568f70950 (empanadas)
- photo-1509722747041-616f39b57569 (deli sandwich)
- photo-1577805947697-89e18249d767 (batido / smoothie)
- photo-1481391319762-47dff72954d9 (tamal)
- photo-1554118811-1e0d58224f24 (counter interior)
- photo-1606755962773-d324e0a13086 (espresso pull)
- photo-1568901346375-23c9450c58cd (breakfast sandwich)
- photo-1517433670267-08bbd4be890f (bakery case / panaderia)
