# STOREFRONT_ANALYSIS.md — Nivam vs 3 Competitors
_Full-storefront UI/UX analysis: homepage + collection page + product page for each site._
_Pages analyzed live on 02 Jul 2026:_
- Nivam: homepage, /collections/shop-all-soap, /products/nivam-neem-tulsi-bar
- Be Minimalist: homepage, /collections/best-sellers, /products/salicylic-lha-2-cleanser
- Accesorios: homepage, /collections/samsung-phone-cases, /products/vivo-y400-pro-...-blue
- Forest Essentials: homepage, /bath-and-body-care/handmade-soaps/sugar-soaps.html, /luxury-sugar-soap-nargis-100g.html

---

## PART A — NIVAM: current state

### A1. Homepage — big improvements since last audit (KEEP all of this)
The homepage is now dramatically better: real SEO title + meta description, trust-badge strip
(Free Shipping · COD · 7-Day Returns · Secure Checkout · Made in Delhi), Find-Your-Match quiz in
the nav + hero, Shop-by-Skin-Type and Shop-by-Ingredient tile sections, a founder story with
photo and signature, a stats band (50+ batches · 200+ orders · 50+ five-star reviews), product
cards with skin-type tags + benefit bullets + badges, a 6-question FAQ, newsletter with 10% off
incentive, Instagram + WhatsApp links in footer, and fixed nav (Sandalwood → /collections/sandalwood,
New Arrivals & Best Sellers → real collections). Excellent work.

### A2. Homepage — remaining issues
1. **Founder image is a .heic file** (`IMG_2774.heic`). HEIC does not render in Chrome/Firefox/
   Windows/Android — most visitors will see a broken image. Convert to .jpg/.webp. **[P0]**
2. **Hero CTA #2 → `/collections/by-ingredient`** — "By Ingredient" is a menu grouping, not a
   real collection; this likely 404s. **[P0 — verify]**
3. **Hero CTA #1 & footer "Soap bars" → `/collections/soap-bars`** — a second "all soaps" handle
   alongside `/collections/shop-all-soap`. Two handles for the same thing splits SEO and risks
   one being empty. Consolidate. **[P1]**
4. **Gift section CTA → `/pages/coming-soon`** and **footer Face / Body / Gift sets →
   `/pages/coming-soon`**. Better than 404s, but three dead-ends in the footer + a homepage CTA
   into a dead-end. Remove/replace until the pages exist (point Gifts at /collections/bundles-gifts). **[P1]**
5. **"Sold out" vs "In stock" contradiction**: homepage/collection cards show "Sold out" text in
   markup, yet the collection filter reports **In stock (5), Out of stock (0)**. Sense renders both
   button states in HTML and hides one with CSS, so this may be a false alarm from text extraction —
   **must be verified visually** in a browser. If buttons really show Sold out, fix inventory /
   "continue selling" settings. **[P0 — verify first]**
6. **Testimonial ↔ catalogue mismatch remains**: a review praises the "Neem & Lemon Peel bar", but
   the Shop-all-soap collection contains only 5 items and Neem & Lemon Peel is not among them
   (Neem & Tulsi ×2, Oat & Honey, Turmeric, Kokum & Rose). Add the product to the collection or
   swap the review. **[P0]**
7. **"Nivam Organics" naming + "organic skincare" copy**: "organic" is a certification-regulated
   claim in India (and the founder story itself criticizes brands "hiding behind the word organic").
   If you don't hold certification, prefer "herbal / natural / clean". At minimum keep it consistent —
   right now the homepage footer says "Herbal & natural" while the product-page footer says
   "Organic skincare". **[P1 — business decision]**

### A3. Collection page (/collections/shop-all-soap) — issues
1. Uses the NEW header/footer (good) with filters + sort (Sense defaults). Functional but bare.
2. **No collection description** — no editorial intro, no craft story, no keywords. Meta title is
   just "Shop all soap – Nivam"; meta description is inherited from homepage. Every competitor has
   a written intro (FE's is a full brand-story paragraph; Accesorios packs the intro with specs +
   price + shipping keywords). **[P1]**
3. Heading renders as "Collection: Shop all soap" — the "Collection:" prefix is theme boilerplate;
   the title itself is lowercase and utilitarian. **[P2]**
4. Filters are only Availability + Price. With 5 products that's fine, but a **skin-type/concern
   chip row** (Oily · Dry · Brightening · Combination) linking to the sub-collections would help
   discovery far more than a price filter. **[P1]**
5. Nothing below the grid: no trust strip, no stats, no sub-collection links, no FAQ — the page
   just ends into the footer. Accesorios closes its collections with "Looking for another model?"
   links + a stats band; do the soap equivalent. **[P2]**
6. Product cards have no star ratings (no reviews app installed anywhere). **[P1]**
7. Missing product: only 5 items; the Neem & Lemon Peel Bar is absent (see A2.6). **[P0]**

### A4. Product page (/products/nivam-neem-tulsi-bar) — issues (the weakest page)
1. **CRITICAL — the product template renders an OLD header and footer**: nav says "Bath and Body"
   and "Hair" (→ /collections/all!), contains the old broken `-copy` URLs
   (`dry-sensitive-skin-copy`, `by-skin-type-copy`, `by-ingredient-copy`), links
   "Shop all soaps" → `/collections/shop-all-soaps` (yet another handle), and the footer is the
   old one ("Organic skincare", Face/Body/Soap bars/Gift sets → `/collections/face` etc. which
   don't exist, "The Journal" newsletter with no incentive). The homepage got the redesign; the
   product template didn't. Align product (and likely all non-home) templates to the global
   header/footer sections. **[P0]**
2. **Only ONE product image**, and its filename is a raw AI prompt
   (`Transform_this_product_photo_into_202606221143.jpg`) — also used as the OG image. You already
   have the 5-image prompt set (clean main / ingredients / in-use / packaging / flat-lay); generate
   and upload with SEO filenames + alt text. **[P0/P1]**
3. **The homepage FAQ promises "the full ingredient list is on every product page" — but there is
   no ingredient list on the product page.** A broken promise is worse than no promise. **[P0]**
4. Bare PDP vs competitors: no benefit ticks, no "Ideal for" (skin type/concern), no How to Use,
   no reviews, no FAQ, no cross-sell, no trust badges near Add to cart, no delivery/dispatch
   expectation (made-to-order = 5–7 days — must be stated where people buy, not only in homepage FAQ),
   no offers block (20% over ₹599 / 5% prepaid exist but aren't shown here). **[P1]**
5. Duplicated H1/H2 title block; a "View full details" link that points to the page itself
   (featured-product section used inside the product template); unit price "Rs 3.49/g" adds noise
   for a 100g soap. **[P2]**
6. Meta description contains a double-encoded entity (`&amp;amp;`) — renders as "&amp;" in Google.
   Title tag is just the product name — no benefit/keyword ("… | Handmade Neem Soap for Acne-Prone
   Skin | Nivam"). No Product JSON-LD (price/availability rich results). **[P1]**
7. Announcement bar differs between templates (homepage shows the "Extra 5% prepaid" line; the
   product page doesn't) — same root cause as #1. **[P1]**

---

## PART B — GOOD POINTS from the three competitors (collection + product focus)

### B1. Be Minimalist (beminimalist.co) — the PDP content masterclass
**Collection/cards:** concern tag under every title ("Acne, Breakouts & Oiliness"); MRP struck
through + sale price + % off; inline size/variant selector and Add-to-cart right on the card;
status badges (Best Seller / New Launch / Trending).
**Product page:**
- 8 gallery images **including a video**.
- **Offers block with named coupon codes** (ATC5, B2G3RDFREE…) listed right above the price.
- **Benefit tick row**: Fragrance Free · Non-comedogenic · Essential-oil free · pH 4.5–5.5.
- Price with MRP strike, % off, and a **GST-inclusive breakdown** ("Base ₹228 + 18% GST ₹41").
- **Pincode delivery checker** (delivery estimate + COD availability inline).
- Structured content blocks: **"What Makes It Potent?"** (ingredient science bullets) →
  **"Ideal For"** (skin type / concerns / age) → **"How to Use"** (+ when: AM/PM).
- **Consumer studies with numbers** ("90% agreed oiliness reduced after 6 washes").
- **Ingredients: 3 spotlight cards + the full INCI list.** Radical transparency.
- **"Goes Well With"** cross-sell with add-to-cart.
- **2,421 reviews**: average score, AI-generated summary, topic percentages, highlighted quotes,
  full reviews with names — massive social proof.
- **Product-spec FAQ**: shelf life, dimensions, SKU, manufacturer, age suitability, pregnancy note.

### B2. Accesorios (accesorios.in) — the conversion-page masterclass (closest model for Nivam)
**Collection page:** SEO editorial intro under the H1 (specs + price + shipping keywords);
**search-within-collection**; rich filters (model, colour, price, material, features, in-stock);
dual-image hover cards with colour swatch links, feature chips (Magnetic Closure · Kickstand ·
Card Slot), % OFF and bundle badges; **"Looking for another model?" sub-collection links** below
the grid; trust reiteration + stats band (500+ hinge cycles · ₹599 · 4.8★) at the bottom.
**Product page:**
- **8 images, every one with descriptive alt text** (front, back, interior, side, texture close-up,
  in-hand, kickstand, made-in-India).
- **Tap-to-copy coupon codes** under the price ("BOGO399 · CASEDEAL1299 · ACCPREP").
- Colour swatches with image previews; "5 colours · all in stock".
- **Compatibility guide** (step-by-step "find your model") — their version of a fit-checker.
- Delivery promise near ATC: "Free delivery in 4–6 working days · Dispatched within 24h · Free COD".
- Trust stats + payment icons (UPI/VISA/RuPay/Paytm/COD) right under Add to cart.
- **WhatsApp-style customer chat testimonials** — wildly authentic Indian social proof.
- **Returns "how it works" in 3 numbered steps.**
- **Details accordion** (made of / fits / inside / in the box / cleaning / wrong model?).
- **Feature specs with hard numbers** (N35 magnet 0.8kg pull · 55° kickstand angle · 1.5mm bezel).
- **Materials story section** with macro shots; a **"₹200 case after 6 weeks vs ours after a year"
  comparison**; a "What's NOT in this cover" negative-space section (No plastic · No glue…).
- Product FAQ; sticky Add-to-cart; support chat widget with canned questions.

### B3. Forest Essentials (forestessentialsindia.com) — the luxury-soap storytelling masterclass
**Collection page (their soaps page = your direct template):** long **editorial intro that tells
the craft story** ("cold process… unprocessed raw Cane Sugar… cured for four weeks") — process
detail AS the selling point; filters by concern and Ayurvedic dosha (Kapha/Vatta/Pitta); each
variant gets a sensory ingredient description right on the listing.
**Product page:** loyalty-points callout ("Soundarya Club members earn 20.4 points"); benefits
list + **free-from list** (no chemicals/parabens/petrochemicals/sulphates); per-ingredient story
blocks (what Nargis oil does for skin); **Directions + an "Insider Edge" care tip** ("avoid a wet
soap dish…") — directly reusable for melt-and-pour bars; complimentary-samples threshold +
WELCOME first-order code in the announcement bar; eco-packaging note.

---

## PART C — What this means for Nivam (summary)
Your homepage is now genuinely competitive. The gap has moved to the **product page** (one image,
no ingredients, no reviews, no delivery expectation, old header/footer) and, secondarily, the
**collection page** (no story, no discovery, no trust close). The playbook: Accesorios' conversion
skeleton + Be Minimalist's content depth + Forest Essentials' craft storytelling — all of which
map 1:1 to a made-to-order soap brand. The prioritized, atomic to-do list with acceptance criteria
is in CHANGE_SPEC.md.

---

## PART D — Visual-layer findings (from Harry's screenshot pack, Site_Analysis.docx, 45 screenshots)
_The screenshots confirm all Part-B findings. Below are the ADDITIONAL patterns only visible
visually — these were not in the earlier text-based analysis._

### D1. Patterns ALL THREE competitors share (Nivam has none of these)
1. **Breadcrumbs** on every collection and product page (Home / Category / Product). Aids
   orientation + SEO breadcrumb rich results.
2. **Dual CTA: "Add to Cart" + "Buy Now"** stacked/side-by-side on the PDP — one-click intent
   capture for ready buyers.
3. **Star rating + review count directly beside the product title** and on collection cards
   ("★ 4.5 | 2,421").
4. **Sticky buy bar** appears on scroll (product name + price + Add to cart pinned to the
   viewport edge) — confirmed visually on Minimalist and Accesorios PDPs.
5. **Desktop filter sidebar** on collection pages (Concern / Ingredient / Price with counts) —
   Minimalist and FE use a persistent left rail; Accesorios uses horizontal chip filters.

### D2. Minimalist — visual specifics
- Vertical thumbnail rail beside the main gallery image; badges rendered on gallery images.
- **Ingredient concentration graphics** (visual % callouts, e.g. "2% Salicylic") — the science
  rendered as design, not paragraphs.
- Clinical-results stats as **large-type % graphics**, not text bullets.
- Reviews UI: **rating-breakdown bars (5★→1★), customer photo uploads, Verified badges**.
- Wishlist (heart) icon on PDP; quantity stepper; "inclusive of all taxes" microcopy under price.

### D3. Forest Essentials — visual specifics
- Collection page opens with a **full-width editorial banner** + breadcrumb + long intro; "Read
  More" expander keeps SEO text from crowding the grid.
- **Hand-drawn botanical illustrations for each key ingredient** on the PDP — signature luxury
  cue, directly reusable for Nivam (neem leaf / tulsi sprig / rose / oat / turmeric line art).
- Gold-accent serif typography, cream palette, generous whitespace — the "luxury spacing" itself
  is the brand signal.
- **Pincode delivery-check widget on the PDP** (so it's not just Minimalist — 2 of 3 have it).
- Cross-sell titled **"Complete Your Ritual"** — superior copy framing vs generic "You may also like".
- Accordion content architecture: Description / Benefits / Key Ingredients / How to Use / Full
  ingredients — keeps a long PDP scannable.

### D4. Accesorios — visual specifics
- **"Find your model" selector embedded at the top of collection pages** (not only homepage).
- **Collection-level FAQ accordion** near the bottom of collection pages.
- **✓/✗ comparison TABLE** ("₹200 case vs Accesorios") — two-column checkmark table, extremely
  scannable; stronger than prose comparison.
- Coupon codes as **bordered tap-to-copy chips** grouped in a box right under the price.
- **Payment-method icon strip** (UPI/Visa/RuPay/Paytm/COD) directly below the buy buttons.
- **WhatsApp floating chat button** on every page.
- WhatsApp-style testimonial screenshots + 3-step returns graphic confirmed as designed sections.

### D5. Net-new items added to CHANGE_SPEC.md from this review
PDP-11 (breadcrumbs), PDP-12 (Buy Now dual CTA), PDP-13 (sticky buy bar — promoted from P2),
COL-05 (collection FAQ), POL-08 (Nivam vs ordinary-soap ✓/✗ comparison table), POL-09 (botanical
ingredient illustrations via Gemini), POL-10 (WhatsApp float button), plus amendments to PDP-05,
PDP-06, PDP-07 and COL-01 noted in the spec.
