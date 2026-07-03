# CLAUDE.md — Nivam Organics Design System
# Store: nivam-8313.myshopify.com  ·  Shopify Sense Theme
# Read this file at the start of every session before making any changes.

---

## PROJECT OVERVIEW

**Brand (official/legal name):** Nivam Organics
**Store URL (current, live):** nivam-8313.myshopify.com
_(No custom domain connected yet. If/when nivamskin.com or another domain is connected, update
this line and the Push Protocol section below — do not assume it's live until confirmed.)_
**Platform:** Shopify — Sense Theme
**Location:** Delhi, India
**Product:** Handcrafted soaps made in small batches

**Brand meaning:** Nivam comes from the Sanskrit root "Niv" meaning base and foundation.
**Brand promise:** Zero parabens. Zero SLS. Zero synthetic fragrance. Zero BS.
**Tone:** Premium yet honest. Artisan yet scientific. Indian heritage meets modern clean beauty.

### Brand name vs. product copy — IMPORTANT DISTINCTION
- **"Nivam Organics" is the certified, official brand/company name.** Use it freely in the logo,
  header wordmark, footer, legal text, page titles, and anywhere the brand itself is named.
- **In product descriptions, marketing copy, and benefit claims, do NOT call the soap itself
  "organic."** Use **natural, herbal, clean, handcrafted** instead (e.g. "a natural soap bar",
  "herbal ingredients", "clean, honest formulas"). This keeps every on-page claim accurate to what
  the copy is actually asserting, while the brand name itself remains Nivam Organics throughout.
- Example — correct: "Nivam Organics presents a natural, herbal soap bar…"
  Example — avoid: "…this organic soap cleanses…" (claim about the product, not the brand)

---

## CURRENT LIVE PRODUCT CATALOGUE (5 soaps — confirmed live, use this for all current work)

1. Oat & Honey Calm Bar — Dry / sensitive skin
2. Turmeric & Coconut Milk Glow Bar — Dry / brightening skin (genuinely translucent bar)
3. Kokum Butter & Rose Nourish Bar — Very dry skin / gifting
4. Neem & Tulsi Bar — Oily / acne-prone skin
5. Neem & Lemon Peel Bar — Oily / acne-prone skin

All five are melt-and-pour, rectangular, opaque — except Turmeric, which is translucent by design.
Every product named anywhere on-site (testimonials, FAQ, etc.) must be one of these five and must
link to a real, working product page.

### Future / aspirational catalogue (NOT live — do not implement against this list)
An earlier draft of this file referenced an 8-product lineup (adding Charcoal & Tea Tree, Coffee &
Coconut Body Scrub, Multani Mitti & Aloe, Sandalwood & Saffron, and a "Rice & Honey Calm Bar" in
place of Oat & Honey). None of these are published on the live store. Keep this list only as a
reference for potential future SKUs — never build sections, copy, or links against it unless the
user explicitly confirms a specific product has gone live.

---

## DESIGN PHILOSOPHY

- Every element should feel handcrafted, not corporate
- Warmth over coldness — cream and forest green, never pure white or pure black
- Gold is used sparingly as an accent — it signals premium without being flashy
- Typography does the heavy lifting — let Cormorant Garamond create luxury
- Generous whitespace — organic beauty customers are discerning, not in a hurry
- Mobile first — 80% of Indian e-commerce customers shop on phones

---

## COLOUR TOKENS

Use these exact hex values everywhere. Never substitute or approximate.

### Forest Greens (primary palette)
```
--forest:         #2D4A2D   /* Primary green — nav links, body accents */
--forest-deep:    #0E3A28   /* Deep green — header bg, hero bg, footer bg */
--forest-ink:     #16291A   /* Darkest — headings, primary text */
--forest-700:     #234B38   /* Mid dark — hover states */
--forest-500:     #3B6347   /* Mid — borders on dark */
--forest-300:     #6E8C73   /* Light — disabled states */
```

### Antique Gold (accent palette)
```
--gold:           #B8923E   /* Primary gold — buttons, CTAs, rules */
--gold-soft:      #C9A961   /* Soft gold — text on dark, announcement bar */
--gold-deep:      #8A6D2C   /* Deep gold — links, hover on light */
--gold-tint:      #EAD9A8   /* Very light gold — selection highlight */
```

### Sage (secondary palette)
```
--sage:           #8FA68C   /* Sage green — icons, decorative */
--sage-soft:      #C3D0BD   /* Soft sage — borders, dividers */
--sage-tint:      #E3EADE   /* Very light sage — image backgrounds, tags */
```

### Warm Neutrals (background palette)
```
--ivory:          #FBF8F2   /* Lightest — card backgrounds, input fields */
--cream:          #F6F1E7   /* Main page background */
--linen:          #EFE7D6   /* Section alternating background */
--sand:           #E3D7C0   /* Borders, dividers on light */
--stone:          #B8AF9E   /* Placeholder text, muted */
--clay:           #9C8F79   /* Secondary text, eyebrows, labels */
```

### Ink (text palette)
```
--ink:            #23271F   /* Primary body text */
--ink-soft:       #4A4E44   /* Secondary body text */
--ink-faint:      #7A7C70   /* Tertiary text, captions */
```

### Borders
```
--border:         rgba(22,41,26,0.14)   /* Light border on cream */
--border-strong:  rgba(22,41,26,0.28)   /* Stronger border */
--border-gold:    rgba(184,146,62,0.45) /* Gold accent border */
--border-dark:    rgba(246,241,231,0.18) /* Border on dark backgrounds */
```

---

## TYPOGRAPHY

### Fonts
- **Headings:** Cormorant Garamond (Google Fonts) — weight 300, 400, 500
- **Body / UI:** Jost (Google Fonts) — weight 300, 400, 500, 600

### Import line (add to top of base.css if not present)
```css
@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;1,300;1,400&family=Jost:wght@300;400;500;600&display=swap');
```

### Type scale
```
Display:   Cormorant Garamond 64–76px, weight 500, line-height 1.04
H1:        Cormorant Garamond 48–64px, weight 500, line-height 1.1
H2:        Cormorant Garamond 36–48px, weight 500, line-height 1.15
H3:        Cormorant Garamond 26–32px, weight 500, line-height 1.2
H4:        Cormorant Garamond 20–24px, weight 500
Body L:    Jost 16–18px, weight 300, line-height 1.7
Body M:    Jost 14–15px, weight 300–400, line-height 1.65
Body S:    Jost 13px, weight 400, line-height 1.6
Eyebrow:   Jost 11px, weight 500, uppercase, letter-spacing 0.22em
Label:     Jost 11–12px, weight 500, uppercase, letter-spacing 0.1–0.16em
Caption:   Jost 12px, weight 400, colour clay (#9C8F79)
```

---

## SPACING SYSTEM

```
--sp-1:  4px
--sp-2:  8px
--sp-3:  12px
--sp-4:  16px
--sp-5:  24px
--sp-6:  32px
--sp-7:  48px
--sp-8:  64px
--sp-9:  80px
--sp-10: 96px
```

Section padding: 80–96px top and bottom on desktop, 48–64px on mobile.

---

## BORDER RADIUS

```
--r-xs:  2px    /* Buttons, badges */
--r-sm:  4px    /* Inputs, small cards */
--r-md:  8px    /* Cards, dropdowns */
--r-lg:  14px   /* Large cards, product images */
--r-xl:  24px   /* Pills, tags */
--r-full: 9999px /* Fully rounded */
```

---

## SHADOWS

```
--shadow-sm:   0 2px 8px rgba(22,41,26,0.07)
--shadow-md:   0 8px 24px rgba(22,41,26,0.09)
--shadow-lg:   0 16px 48px rgba(22,41,26,0.11)
--shadow-gold: 0 6px 20px rgba(184,146,62,0.22)
```

---

## MOTION

```
--ease: cubic-bezier(0.33, 0, 0.2, 1)
--dur:  240ms
```

All transitions use: transition: all var(--dur) var(--ease)

---

## COMPONENT RULES

### Announcement Bar
- Background: --forest-deep (#0E3A28)
- Text: --gold-soft (#C9A961)
- Font: Jost 11px, uppercase, letter-spacing 0.16em
- Text content: "Complimentary delivery on orders over ₹499 · Made to order in Delhi · Zero SLS · Zero Parabens"
- Padding: 10px 0

### Header / Navigation
- Background: --cream (#F6F1E7)
- Border bottom: 1px solid --border
- Logo / wordmark: Cormorant Garamond 22px, letter-spacing 0.3em, uppercase, colour --forest
- Nav links: Jost 12px, uppercase, letter-spacing 0.06em, colour --forest-ink at 75% opacity
- Nav link hover: opacity 100%, colour --forest
- Active nav link: opacity 100%, 1px solid --gold underline, padding-bottom 2px
- Cart icon: --forest-ink, hover colour --gold
- Cart count bubble: --gold background, --forest-ink text, Jost 10px bold

### Hero / Banner Section
- Background: --forest-deep (#0E3A28)
- Heading: Cormorant Garamond 76px, weight 500, colour --cream, line-height 1.04
- Eyebrow above heading: Jost 11px, uppercase, letter-spacing 0.22em, colour --gold-soft
- Subtext: Jost 18px, weight 300, colour cream at 66% opacity, max-width 520px
- Primary button: --gold background, --forest-ink text
- Ghost button: transparent background, cream border, cream text

### Buttons
- Primary: background --forest (#2D4A2D), text --gold-soft, border --forest, border-radius 2px
- Primary hover: background --forest-deep, text --gold, box-shadow --shadow-gold
- Gold variant: background --gold, text --forest-ink, border --gold
- Secondary / outline: transparent background, --forest text, 1px --forest border
- Secondary hover: --forest background, --gold-soft text
- Ghost (dark bg): transparent, cream border, cream text
- All buttons: Jost 12px, weight 500, uppercase, letter-spacing 0.1em, padding 14px 32px
- Border radius: 2px (--r-xs) — slightly square, not fully rounded

### Product Cards
- Background: --ivory (#FBF8F2)
- Border: 1px solid --border
- Border radius: --r-lg (14px)
- Shadow: --shadow-sm
- Hover: translateY(-3px), shadow --shadow-md — smooth transition
- Image area background: --sage-tint (#E3EADE)
- Product name: Cormorant Garamond 18px, weight 400, colour --forest-ink
- Skin type / descriptor: Jost 12px, uppercase, letter-spacing 0.06em, colour --clay
- Price: Jost 16px, weight 500, colour --forest
- Badge (New, Bestseller): --forest-deep background, --gold-soft text, Jost 10px, letter-spacing 0.12em, border-radius 2px

### Product Detail Page
- Title: Cormorant Garamond 48px, weight 500, --forest-ink
- Gold tick rule: 48px wide, 2px height, colour --gold, display block below title, margin 16px 0
- Vendor / eyebrow: Jost 11px, uppercase, letter-spacing 0.22em, colour --gold-deep
- Description: Jost 15px, weight 300, colour --ink-soft, line-height 1.7
- Price: Jost 24px, weight 400, colour --ink
- Image area: background --sage-tint, border-radius --r-lg, 1px border --border
- Ingredient tags: --linen background, --forest text, 1px border --border, Jost 12px, border-radius --r-xl (pill shape)
- Made to order badge: --sage-tint background, --forest text, 1px --sage-soft border, Jost 11px uppercase

### Trust Strip (below hero)
- Background: --linen (#EFE7D6)
- Padding: 22px 48px
- Icon label: Cormorant Garamond 20px, --forest-ink
- Icon text: Jost 13px, weight 300, --ink-soft, line-height 1.7
- Three columns: "Zero BS ingredients" · "Handcrafted in Delhi" · "Made to order · Always fresh"

### Testimonials / Reviews
- Background: --cream
- Quote text: Cormorant Garamond 22px, italic, weight 300, --forest-ink, line-height 1.55
- Author: Jost 11px, uppercase, letter-spacing 0.14em, --clay
- Star colour: --gold (#B8923E)

### Cart Drawer
- Background: --cream
- Header background: --forest-deep
- Header title: Cormorant Garamond 22px, weight 500, --cream
- Item name: Cormorant Garamond 16px, --forest-ink
- Price: Jost, --forest, weight 500
- Footer background: --ivory
- Footer border top: 1px solid --border

### Forms and Inputs
- Border: 1px solid --border-strong
- Border radius: --r-sm (4px)
- Background: --ivory
- Font: Jost
- Focus: border-colour --forest, box-shadow 0 0 0 3px rgba(184,146,62,0.18)
- Label: Jost 11px, uppercase, letter-spacing 0.08em, --clay

### Footer
- Background: --forest-deep (#0E3A28)
- Padding: 64px 48px top, 36px bottom
- Column headings: Jost 11px, uppercase, letter-spacing 0.16em, --gold-soft, weight 500
- Body text and links: Jost 13px, weight 300, cream at 66% opacity
- Link hover: cream at 100%
- Newsletter input: transparent background, 1px --border-dark border, cream text
- Newsletter button: --gold background, --forest-ink text
- Copyright strip: border-top 1px solid gold at 18% opacity, Jost 12px, cream at 40% opacity

### Section Headings (centred)
- Eyebrow: Jost 11px, uppercase, letter-spacing 0.22em, --gold-deep — displayed above heading
- Heading: Cormorant Garamond, --forest-ink, weight 500
- Subtext: Jost 15px, weight 300, --ink-soft, max-width 560px, centred
- Gold tick rule: 48px wide, 2px, --gold, centred, margin 18px auto 0 — displayed below heading

### Mobile Menu Drawer
- Background: --forest-deep
- Menu links: Cormorant Garamond 28px, weight 400, --cream
- Submenu links: Jost 13px, uppercase, letter-spacing 0.06em, cream at 65% opacity

---

## SENSE THEME SPECIFIC NOTES

- The Sense theme uses Dawn-based Liquid sections — customise CSS in assets/base.css
- Sense has a sticky Add to Cart bar on product pages — style with --ivory background
- Sense product page uses accordion tabs for description sections — Jost 12px label, uppercase
- Sense thumbnail gallery: active thumbnail gets 1px --gold border
- Always add styles at the END of assets/base.css — never delete existing styles
- Test every change on mobile view before marking section complete
- Sense uses color-scheme classes for section backgrounds — override with specific selectors

---

## WHAT NOT TO DO

- Never use pure white (#FFFFFF) as a background — use --ivory or --cream instead
- Never use pure black (#000000) for text — use --ink (#23271F) or --forest-ink
- Never use a sans-serif font for headings — always Cormorant Garamond
- Never make buttons fully rounded — border-radius must be 2px (--r-xs)
- Never delete existing Sense theme CSS — only append new styles at the bottom
- Never push to the live store without previewing on mobile first
- Never use synthetic-looking colours — everything should feel warm and organic (visually — see
  brand-name-vs-copy rule above for the separate "organic" wording rule)
- Never call the product itself "organic" in copy — see Brand name vs. product copy above

---

## PRODUCT CATALOGUE
See "CURRENT LIVE PRODUCT CATALOGUE" near the top of this file. That section is the single
source of truth — it supersedes any other product list you may encounter in older notes.

---

## SESSION WORKFLOW

At the start of every Claude Code session:
1. Read this CLAUDE.md file completely
2. Read assets/base.css to understand current state
3. Read sections/header.liquid and sections/footer.liquid
4. Confirm you understand the Nivam design system before making changes
5. Make changes section by section — complete one section fully before moving to the next
6. After each change, remind the user to check the localhost:9292 preview

---

## PUSH PROTOCOL

Before pushing to the live store:
1. Confirm all sections look correct in the localhost preview
2. Check mobile view for each section
3. Create a backup: duplicate current live theme named "Sense - pre-Nivam backup [date]"
4. Run: shopify theme push --store nivam-8313.myshopify.com
5. Verify nivam-8313.myshopify.com live after push
_(Update the store URL here if/when a custom domain is connected — confirm with the user first.)_

**Note:** this manual protocol is the human step taken AFTER the automated review loop passes.
See the imported workflow file below for the versioning/guardrail rules that govern everything
before this point — the implement phase itself must never run theme push.

---

## IMPROVEMENT-LOOP WORKFLOW (imported)

The Fable-5-analyzes / Opus-4.8-implements / Fable-5-reviews loop, versioning rules, and hard
guardrails for the CHANGE_SPEC.md-driven improvement backlog live in a separate file so they can
be updated independently of this design system. Loaded automatically by Claude Code:

@CLAUDE.workflow.md
