# CHANGE_SPEC.md — Nivam Theme Improvement Backlog
_Source: STOREFRONT_ANALYSIS.md (02 Jul 2026). One item = one commit = one version tag._
_Format per CLAUDE.md rules: implement top-to-bottom, run `shopify theme check` before each commit,_
_commit as `vX.Y.Z <ID>: <summary>`, then `git tag vX.Y.Z`._

⚠ Items marked **[ADMIN]** are Shopify Admin changes (navigation, products, collections, redirects),
not theme-code changes — Harry does these in the Shopify dashboard; Claude Code should skip them
but may verify their effects in templates.

---

## P0 — Broken / blocking

### FIX-01 [P0] Product template renders outdated header & footer
- Source: Nivam PDP audit A4.1
- Why: PDP shows old nav ("Bath and Body", "Hair"→/collections/all, `-copy` URLs) and old footer
  ("Organic skincare", dead /collections/face|body|gift-sets links) while homepage shows the new ones.
- Files likely touched: `layout/theme.liquid`, `sections/header-group.json`,
  `sections/footer-group.json`, `templates/product.json`, `config/settings_data.json`
- Acceptance criteria:
  - Product page header nav is identical to homepage header nav (same items, same URLs).
  - No `-copy` URL appears anywhere in rendered nav on any template.
  - Product page footer matches homepage footer (Herbal & natural tagline, IG + WhatsApp, 10% signup).
  - Announcement bar messages identical across home, collection, product templates.
- Version bump: minor

### FIX-02 [P0] Founder image .heic → web-safe format
- Source: A2.1
- Why: `IMG_2774.heic` will not render in Chrome/Firefox/most Android — broken founder section.
- Files: image asset replacement + `sections/` image-with-text reference (or templates/index.json)
- Acceptance criteria:
  - Founder section references a .jpg or .webp with an SEO filename
    (e.g. `nivam-founder-harish-singh-delhi-studio.jpg`) and alt text.
  - No .heic file referenced anywhere in the theme.
- Version bump: patch

### FIX-03 [P0] [ADMIN] Verify buyability — "Sold out" vs "In stock (5)" contradiction
- Source: A2.5 / A3
- Why: Markup shows Sold out; collection filter says all 5 in stock. Must confirm in a browser.
- Steps: open homepage + PDP in browser → if buttons show "Add to cart", close this item as
  false alarm; if "Sold out", fix Admin → Products → inventory ("Continue selling when out of stock"
  or set quantity) for all 5 products.
- Acceptance criteria: Add to cart is clickable on PDP and cards; a test item can be added to cart.
- Version bump: none (admin) — record outcome in CHANGELOG.

### FIX-04 [P0] [ADMIN] Neem & Lemon Peel Bar missing from catalogue/collection
- Source: A2.6 / A3.7
- Why: Testimonial praises it; the Shop-all-soap collection doesn't contain it (5 items, none is it).
- Steps: publish the Neem & Lemon Peel Bar product and add to shop-all-soap + oily-acne-skin
  collections, OR replace the testimonial with one naming an existing product.
- Acceptance criteria: every product named in any on-site testimonial exists, is published, and
  is reachable from Shop all soap.
- Version bump: patch (if testimonial copy edited in theme) / none (admin)

### FIX-05 [P0] Hero CTA → /collections/by-ingredient (likely 404)
- Source: A2.2
- Files: `templates/index.json` (slideshow section settings)
- Acceptance criteria: hero slide 2 CTA resolves 200 to a real page — either a created
  "by-ingredient" landing/collection or /collections/shop-all-soap. No homepage CTA returns 404.
- Version bump: patch

### FIX-06 [P0] Missing ingredient list on PDP (homepage FAQ promises it)
- Source: A4.3
- Why: FAQ says "full ingredient list is on every product page" — currently false.
- Files: `sections/main-product.liquid` (add collapsible "Ingredients" tab reading from metafield
  `product.metafields.custom.ingredients` with description fallback) + [ADMIN] fill metafields.
- Acceptance criteria: each of the 5 PDPs shows a complete ingredient list in a collapsible block;
  block renders nothing gracefully if metafield empty (no empty accordion).
- Version bump: minor

---

## P1 — Product page rebuild (the big gap)

### PDP-01 [P1] Multi-image gallery per product (5 images)
- Source: B2 (Accesorios 8-image gallery), Harry's existing prompt set
- Steps: [ADMIN/Gemini] generate the 5 image types per soap from the Google Flow prompt file,
  upload with the SEO filenames + alt text already specified in that file.
- Theme files: none expected (Sense gallery handles multiples); verify thumbnails render.
- Acceptance criteria: every PDP has ≥4 images, all with descriptive alt text, zero raw-AI-prompt
  filenames remaining (incl. the OG image).
- Version bump: none (assets) / patch if gallery settings tweaked

### PDP-02 [P1] Benefit tick row under title
- Source: B1 (Minimalist: Fragrance Free · Non-comedogenic · pH)
- Files: `sections/main-product.liquid` or a new snippet; per-product metafield
  `custom.benefit_ticks` (list).
- Acceptance criteria: PDP shows 3–4 tick badges (e.g. Zero SLS · Handmade in small batches ·
  Made to order · For oily/acne-prone skin) sourced from metafields, styled consistently mobile+desktop.
- Version bump: minor

### PDP-03 [P1] "Ideal For" + "How to Use" + care-tip blocks
- Source: B1 (Ideal For / How to Use), B3 (FE "Insider Edge" soap-care tip)
- Files: `sections/main-product.liquid` collapsible rows; metafields `custom.ideal_for`,
  `custom.how_to_use`, `custom.care_tip`.
- Acceptance criteria: PDP renders Skin type / Concerns under "Ideal for"; usage steps under
  "How to use"; a bar-care tip ("keep on a drained dish, away from standing water") under "Care".
- Version bump: minor

### PDP-04 [P1] Made-to-order expectation + trust row near Add to cart
- Source: B2 (delivery promise + payment icons near ATC), Nivam FAQ content
- Files: `sections/main-product.liquid` / snippet
- Acceptance criteria: directly below ATC: "Crafted fresh after you order · dispatch in 5–7 days ·
  delivery 2–3 days metros" + icons row (Free shipping ≥₹499 · COD · 7-day returns · Secure payment).
- Version bump: minor

### PDP-05 [P1] Offers block with tap-to-copy codes
- Source: B1/B2 coupon blocks
- Files: new snippet `snippets/offers-block.liquid` rendered on PDP (and optionally cart)
- Acceptance criteria: PDP lists live offers (Flat 20% over ₹599 · Extra 5% prepaid) with code +
  one-tap copy (JS clipboard, with fallback), matching the announcement bar claims exactly.
- Version bump: minor

### PDP-06 [P1] Reviews: install app + render stars on PDP and cards
- Source: B1 (2,421-review social proof), B2 (4.8★)
- Steps: [ADMIN] install a free reviews app (e.g. Judge.me free tier); theme: render star snippet
  on product cards + PDP review section.
- Acceptance criteria: PDP shows review widget; cards show stars when a product has ≥1 review;
  no layout shift on mobile.
- Version bump: minor

### PDP-07 [P1] Cross-sell "Pairs well with"
- Source: B1 "Goes Well With"
- Files: `templates/product.json` add related/complementary-products section (Sense supports
  Search & Discovery complementary products) + [ADMIN] set pairings (Neem&Tulsi ↔ Pack of 2 ↔
  Turmeric; Oat&Honey ↔ Kokum&Rose; all → Bundles & Gifts).
- Acceptance criteria: every PDP shows 2–4 recommendations with working add-to-cart/links.
- Version bump: minor

### PDP-08 [P1] Product SEO: title pattern, meta fix, JSON-LD
- Source: A4.6
- Files: `layout/theme.liquid` / `snippets/meta-tags.liquid`, new `snippets/product-schema.liquid`
- Acceptance criteria: PDP title = "{Product} | Handmade {key ingredient} Soap | Nivam";
  meta description has no double-encoded entities; valid Product JSON-LD (name, image, price,
  availability, brand) passes Google Rich Results test; FAQ JSON-LD if PDP FAQ present.
- Version bump: minor

### PDP-09 [P1] PDP FAQ accordion (product-specific)
- Source: B1 product-spec FAQ, B2 FAQ
- Files: section/snippet + metafields or reuse global FAQ content filtered per product
- Acceptance criteria: PDP shows 4–6 Q&As (shelf life 6 months, dispatch 5–7 days, weight/size,
  sensitive-skin note, storage); collapsible; no duplication with the Ingredients block.
- Version bump: minor

### PDP-10 [P1] Remove duplicate title block + self-referencing "View full details"
- Source: A4.5
- Files: `templates/product.json` (remove featured-product section misuse), `sections/main-product.liquid`
- Acceptance criteria: exactly one H1 on PDP; no "View full details" link pointing to the current URL;
  unit-price display disabled for single-size bars.
- Version bump: patch

---

## P1 — Collection page upgrade

### COL-01 [P1] Collection description: craft-story intro + SEO
- Source: B3 (FE editorial intro), B2 (keyworded intro)
- Steps: [ADMIN] write collection descriptions (2 short paragraphs: cold-process/melt-&-pour craft,
  made-to-order freshness, zero SLS — plus keywords "handmade soap online India, natural soap Delhi");
  theme: ensure description renders above grid, add unique meta description per collection.
- Acceptance criteria: shop-all-soap (and the 4 skin-type collections) each render a unique intro;
  each has a unique <title> and meta description.
- Version bump: minor

### COL-02 [P1] Skin-type chip row above the grid
- Source: A3.4, B2 sub-collection links
- Files: new snippet/section on `templates/collection.json`
- Acceptance criteria: pill links (Oily/Acne · Dry/Sensitive · Combination · Brightening · All)
  above the product grid on every collection, current one highlighted; all resolve 200.
- Version bump: minor

### COL-03 [P1] Collection close-out: trust strip + stats + link row below grid
- Source: B2 (Accesorios collection footer pattern)
- Files: `templates/collection.json` reuse existing homepage multicolumn/stats sections
- Acceptance criteria: below pagination: trust icons row + "50+ batches · 200+ orders · 50+ 5★"
  stats + a "Not sure which bar?" banner linking the Find-Your-Match quiz.
- Version bump: minor

### COL-04 [P2] Heading polish
- Files: `sections/main-collection-banner.liquid` (remove "Collection:" visually-hidden leak if
  rendering, ensure Title Case "Shop All Soap")
- Acceptance criteria: H1 reads "Shop All Soap" (or per-collection name) with no "Collection:" prefix.
- Version bump: patch

---

## P1 — Site-wide link/handle hygiene

### NAV-01 [P1] [ADMIN] Consolidate the three "all soaps" handles
- Why: `/collections/shop-all-soap` (nav) vs `/collections/soap-bars` (hero+footer) vs
  `/collections/shop-all-soaps` (old PDP nav) split SEO and confuse maintenance.
- Steps: pick ONE canonical handle (recommend shop-all-soap) → point every nav/footer/hero/CTA
  reference at it → create URL redirects for the other two in Admin → delete/unpublish duplicates.
- Acceptance criteria: `grep -r "soap-bars\|shop-all-soaps" templates/ sections/ config/` returns
  nothing; old URLs 301 to the canonical.
- Version bump: patch (theme refs) + admin redirects

### NAV-02 [P1] Kill remaining dead-end links (coming-soon)
- Files: `sections/footer.liquid` / footer-group settings, `templates/index.json` (gift CTA)
- Acceptance criteria: footer contains no links to /pages/coming-soon (Face/Body removed or grouped
  under a single "Coming soon" label without links; Gift sets → /collections/bundles-gifts);
  homepage gift CTA → /collections/bundles-gifts.
- Version bump: patch

---

## P2 — Polish / later

### POL-01 [P2] WhatsApp-style testimonials section (homepage or PDP)
- Source: B2 — authentic Indian social proof format. Build only with REAL customer messages
  (screenshot-style section fed by metaobjects); never fabricate.
### POL-02 [P2] Feature-specs-with-numbers block ("100g bar · cures X days · pH-balanced" only if
  factually verified) — B2's numeric-specs pattern adapted honestly.
### POL-03 [P2] "What's NOT in this bar" negative-space section (No SLS · No parabens · No synthetic
  fragrance · No palm oil?) — verify every claim before shipping copy.
### POL-04 [P2] Materials/ingredient macro-photo story section on PDP (B2 materials + B3 ingredient
  stories) — needs Gemini macro shots of oats/neem/rose petals etc.
### POL-05 [P2] Pincode delivery checker (B1) — requires an app or courier API; park until volume justifies.
### POL-06 [P2] Sticky add-to-cart on mobile PDP.
### POL-07 [P2] Loyalty/points teaser (B3 Soundarya-style) — park until repeat-purchase volume exists.

---

## Suggested commit order
FIX-01 → FIX-02 → FIX-05 → NAV-02 → PDP-10 (all quick, unblock everything) →
FIX-03/FIX-04 [ADMIN in parallel] → FIX-06 → PDP-02 → PDP-03 → PDP-04 → PDP-05 → PDP-08 →
PDP-09 → PDP-06/PDP-07 [need admin] → COL-01 → COL-02 → COL-03 → NAV-01 → COL-04 → P2 items.

---

# UPDATE — 03 Jul 2026: items added from screenshot review (Site_Analysis.docx)
_Source: PART D of STOREFRONT_ANALYSIS.md. Append-only; existing IDs unchanged._

## Amendments to existing items
- **PDP-05 (offers block):** render codes as bordered **tap-to-copy chips** grouped in one box
  under the price (Accesorios pattern), not a text list.
- **PDP-06 (reviews):** pick an app that supports **photo uploads + rating-breakdown bars +
  Verified badge** (Judge.me free tier does); show "★ x.x | n reviews" beside the PDP title and
  on collection cards.
- **PDP-07 (cross-sell):** title the section **"Complete Your Ritual"** (FE framing) instead of
  "You may also like".
- **PDP-04 (trust row):** add a **payment-method icon strip** (UPI · Visa · Mastercard · RuPay ·
  COD) under the buy buttons.
- **COL-01 (collection intro):** long SEO text goes behind a **"Read More" expander** (FE pattern)
  so the grid stays above the fold.

## New items

### PDP-11 [P1] Breadcrumbs on product + collection templates
- Source: D1.1 — all three competitors
- Files: `sections/main-product.liquid`, `sections/main-collection-banner.liquid` or snippet;
  add BreadcrumbList JSON-LD.
- Acceptance criteria: PDP shows Home / Shop All Soap / {Product}; collections show Home /
  {Collection}; links resolve 200; valid BreadcrumbList schema.
- Version bump: minor

### PDP-12 [P1] "Buy Now" dynamic checkout button alongside Add to cart
- Source: D1.2
- Files: `sections/main-product.liquid` (enable Sense's dynamic checkout / payment button setting)
- Acceptance criteria: PDP shows Add to cart + Buy Now (dynamic checkout) stacked, styled
  distinctly; both functional on mobile + desktop.
- Version bump: patch

### PDP-13 [P1] Sticky buy bar on scroll (mobile-first) — promoted from POL-06
- Source: D1.4 — confirmed on Minimalist + Accesorios
- Files: new snippet/section with product title, price, ATC; shown after hero scrolls out.
- Acceptance criteria: on mobile, scrolling past the main ATC reveals a pinned bottom bar with
  working Add to cart; no layout shift; dismissible not required.
- Version bump: minor

### COL-05 [P1] Collection-level FAQ accordion
- Source: D4 — Accesorios closes collections with FAQ
- Files: `templates/collection.json` reuse collapsible-content section; 3–4 Q&As (dispatch time,
  which bar for my skin → quiz link, shelf life, COD).
- Acceptance criteria: every collection renders the FAQ below the grid; FAQPage JSON-LD only on
  one canonical page (avoid duplicate schema site-wide).
- Version bump: minor

### POL-08 [P2] "Ordinary soap vs Nivam" ✓/✗ comparison table on PDP
- Source: D4 — Accesorios ₹200-case comparison table format
- Note: table format (two columns, check/cross icons), honest rows only (SLS, synthetic fragrance,
  batch freshness, made-to-order). Every claim verified before shipping copy.

### POL-09 [P2] Botanical line-art ingredient illustrations
- Source: D3 — FE's hand-drawn ingredient art
- Steps: Gemini prompts for consistent line-art set (neem leaf, tulsi, rose, oat, turmeric root,
  coconut, kokum, honey, lemon peel) in one style; use in PDP Key-Ingredients block and
  collection tiles.

### POL-10 [P2] WhatsApp floating chat button site-wide
- Source: D4
- Files: small snippet in `layout/theme.liquid` (wa.me link, lazy-loaded icon)
- Acceptance criteria: floating button bottom-right on all templates, opens WhatsApp chat,
  doesn't overlap sticky buy bar (offset when both present).

## Revised commit-order note
Insert PDP-11 and PDP-12 into the quick-wins batch (after PDP-10); PDP-13 after PDP-04;
COL-05 with the other COL items. POL-06 is superseded by PDP-13.
