---
name: toc-website-standards
description: "ToC (To Consumer / DTC) website block library for e-commerce brands. Use when building any consumer-facing online store, DTC brand homepage, collection page, or product detail page (PDP). Covers beauty, wellness, fashion, food, lifestyle, and general e-commerce verticals. Provides 62 reusable, tokenized HTML blocks — announcement bars, navigations, mega menus, heroes, trust bars, product grids, review sections, CTAs, footers, collection page components, and PDP sections. Trigger this skill whenever the user wants to build a DTC/e-commerce website, consumer brand homepage, Shopify-style storefront, product landing page, or asks for sections like hero banners with product cards, review carousels, subscribe-and-save CTAs, product detail galleries, or collection filter grids. Also trigger when the user mentions skincare, supplements, vitamins, haircare, cosmetics, wellness products, protein powder, probiotics, or any consumer product brand website. Trigger for Chinese requests like DTC首页, 电商网站, 产品详情页, 集合页, 护肤品牌官网. This is NOT for B2B/corporate/SaaS sites (use tob-website-standards instead), NOT for Shopify Liquid/schema development, NOT for admin panels or dashboards. If the user wants ANY consumer-facing e-commerce storefront with product cards, add-to-cart buttons, star ratings, or shopping features — this skill applies."
---

# ToC Website Block Library

A modular library of **62 page blocks** extracted from production DTC (Direct-to-Consumer) e-commerce websites.
Each block is self-contained (HTML + scoped CSS + optional JS), uses **abstract design tokens** for visual theming, and can be assembled into complete homepages, collection pages, and product detail pages (PDPs).

## Quick Start

1. **Choose blocks** from the catalog below
2. **Define tokens** — pick a token preset from `design-tokens.md` or create your own
3. **Include base utilities** — CSS reset, container, buttons, reveal animations from `base-utilities.md`
4. **Read block files** — load each selected block's HTML file and customize content
5. **Assemble** — combine blocks top-to-bottom in page order

## Block Catalog

### Announcement Bar (4)

| Block | File | Layout | Style Tags |
|-------|------|--------|------------|
| **Announcement v1** | `blocks/announcement/announcement-v1-rotating-arrows.html` | Left/right arrows + multi-message rotating | `clean-warm` `interactive` |
| **Announcement v2** | `blocks/announcement/announcement-v2-marquee-scroll.html` | CSS infinite scrolling text marquee | `dark-premium` `animated` |
| **Announcement v3** | `blocks/announcement/announcement-v3-rotating-dots-close.html` | Dot indicators + close button + rotating | `editorial-bold` `interactive` |
| **Announcement v4** | `blocks/announcement/announcement-v4-static.html` | Static single-line announcement | `clean-warm` `minimal` |

### Nav (5)

| Block | File | Layout | Style Tags |
|-------|------|--------|------------|
| **Nav v1** | `blocks/nav/nav-v1-center-logo-megamenu.html` | Centered logo, links both sides, mega menu trigger | `clean-warm` `megamenu` |
| **Nav v2** | `blocks/nav/nav-v2-two-tier-department.html` | Two-tier: top utility bar + main nav with department links | `editorial-bold` `layered` |
| **Nav v3** | `blocks/nav/nav-v3-frosted-glass-bar.html` | Frosted glass backdrop-filter bar with separator dots | `dark-premium` `glassmorphism` |
| **Nav v4** | `blocks/nav/nav-v4-floating-pill.html` | Floating pill-shaped nav + off-canvas product panel | `dark-premium` `animated` |
| **Nav v5** | `blocks/nav/nav-v5-typographic-minimal.html` | All-text, no icons, transparent header | `editorial-bold` `minimal` |

### Mega Menu (4)

| Block | File | Layout | Style Tags |
|-------|------|--------|------------|
| **Mega Menu v1** | `blocks/megamenu/megamenu-v1-split-category-products.html` | Left category links + right product thumbnails | `clean-warm` `split-layout` |
| **Mega Menu v2** | `blocks/megamenu/megamenu-v2-editorial-4col-grid.html` | 4-column: promo + circular product images + link lists | `editorial-bold` `grid` |
| **Mega Menu v3** | `blocks/megamenu/megamenu-v3-links-featured-product.html` | Multi-column links + single large featured product card | `dark-premium` `conversion` |
| **Mega Menu v4** | `blocks/megamenu/megamenu-v4-links-promo-cards.html` | Left link columns + right 3 promotional image cards | `clean-warm` `grid` |

### Hero (6)

| Block | File | Layout | Style Tags |
|-------|------|--------|------------|
| **Hero v1** | `blocks/hero/hero-v1-image-stats-overlay.html` | Rounded card image + frosted glass stats carousel overlay | `clean-warm` `data-driven` |
| **Hero v2** | `blocks/hero/hero-v2-video-bg-product-card.html` | Fullscreen video background + floating product card CTA | `dark-premium` `video-bg` `conversion` |
| **Hero v3** | `blocks/hero/hero-v3-slideshow-pastel.html` | Image slideshow + custom cursor + play/pause controls | `editorial-bold` `interactive` |
| **Hero v4** | `blocks/hero/hero-v4-slideshow-dark-gradient.html` | Image slideshow + dark gradient overlay + neon accents | `dark-premium` `bold` |
| **Hero v5** | `blocks/hero/hero-v5-static-minimal.html` | Single image, minimal text overlay | `clean-warm` `minimal` |
| **Hero v6** | `blocks/hero/hero-v6-image-trust-icons.html` | Single hero image + trust icon row below | `dark-premium` `trust-signal` |

### Trust Bar (3)

| Block | File | Layout | Style Tags |
|-------|------|--------|------------|
| **Trust v1** | `blocks/trust/trust-v1-icon-text-marquee.html` | Icons + text in infinite horizontal scroll | `clean-warm` `animated` |
| **Trust v2** | `blocks/trust/trust-v2-static-icon-strip.html` | Static row of trust/certification icons | `dark-premium` `minimal` |
| **Trust v3** | `blocks/trust/trust-v3-text-only-marquee.html` | Text-only scrolling marquee, no icons | `dark-premium` `animated` |

### Category (4)

| Block | File | Layout | Style Tags |
|-------|------|--------|------------|
| **Category v1** | `blocks/category/category-v1-card-slider-overlay.html` | Horizontal slider cards + hover detail overlay | `clean-warm` `interactive` |
| **Category v2** | `blocks/category/category-v2-split-collection-showcase.html` | Left thumbnail carousel + right large feature image | `editorial-bold` `split-layout` |
| **Category v3** | `blocks/category/category-v3-static-color-grid.html` | Static colored cards with hover effect | `clean-warm` `grid` |
| **Category v4** | `blocks/category/category-v4-portrait-banner-reveal.html` | Tall portrait images + hover slide-out detail panel | `editorial-bold` `interactive` |

### Products (5)

| Block | File | Layout | Style Tags |
|-------|------|--------|------------|
| **Products v1** | `blocks/products/products-v1-filterable-bestseller-slider.html` | Dropdown filter + badge + star rating + horizontal scroll | `clean-warm` `interactive` `conversion` |
| **Products v2** | `blocks/products/products-v2-video-reel-carousel.html` | Short video reel carousel (TikTok/Reels style) | `editorial-bold` `video-bg` |
| **Products v3** | `blocks/products/products-v3-info-top-slider.html` | Info above image + hover swap image + slider | `clean-warm` `interactive` |
| **Products v4** | `blocks/products/products-v4-lifestyle-grid-pricing.html` | 3-column static grid + lifestyle images + subscription pricing | `dark-premium` `grid` `conversion` |
| **Products v5** | `blocks/products/products-v5-minimal-editorial-slider.html` | Minimal two-image hover swap, editorial layout | `editorial-bold` `minimal` |

### Reviews (3)

| Block | File | Layout | Style Tags |
|-------|------|--------|------------|
| **Reviews v1** | `blocks/reviews/reviews-v1-video-mosaic-trustbadge.html` | Video testimonial mosaic grid + Trustpilot badge | `dark-premium` `trust-signal` `video-bg` |
| **Reviews v2** | `blocks/reviews/reviews-v2-image-text-pair-carousel.html` | UGC image + text review paired carousel | `clean-warm` `interactive` |
| **Reviews v3** | `blocks/reviews/reviews-v3-video-cards-interactive.html` | Playable video cards + category filter tags | `dark-premium` `interactive` |

### CTA (4)

| Block | File | Layout | Style Tags |
|-------|------|--------|------------|
| **CTA v1** | `blocks/cta/cta-v1-fullbleed-image-centered.html` | Full-width background image + centered text + button | `clean-warm` `conversion` |
| **CTA v2** | `blocks/cta/cta-v2-subscribe-save-card.html` | Background image + floating subscribe-and-save card | `clean-warm` `conversion` |
| **CTA v3** | `blocks/cta/cta-v3-promo-carousel.html` | Multiple promotional offers in carousel | `editorial-bold` `interactive` |
| **CTA v4** | `blocks/cta/cta-v4-split-panel-dual-category.html` | Two-panel side-by-side category promotion | `editorial-bold` `split-layout` |

### Process (2)

| Block | File | Layout | Style Tags |
|-------|------|--------|------------|
| **Process v1** | `blocks/process/process-v1-connected-steps-svg.html` | Numbered steps + SVG dashed connector + frosted glass cards | `dark-premium` `process` |
| **Process v2** | `blocks/process/process-v2-comparison-table.html` | Us vs Them comparison table | `dark-premium` `data-driven` |

### Experts (3)

| Block | File | Layout | Style Tags |
|-------|------|--------|------------|
| **Experts v1** | `blocks/experts/experts-v1-medical-support-lottie.html` | Lottie animation cards + medical credentials | `dark-premium` `animated` |
| **Experts v2** | `blocks/experts/experts-v2-expert-cards-certifications.html` | Expert photo + quote + certification badges | `dark-premium` `trust-signal` |
| **Experts v3** | `blocks/experts/experts-v3-ingredient-showcase-video.html` | Ingredient cards + video split layout | `dark-premium` `split-layout` |

### Press (1)

| Block | File | Layout | Style Tags |
|-------|------|--------|------------|
| **Press v1** | `blocks/press/press-v1-interactive-quote-logos.html` | Click logo to reveal pull quote | `dark-premium` `interactive` |

### Story (3)

| Block | File | Layout | Style Tags |
|-------|------|--------|------------|
| **Story v1** | `blocks/story/story-v1-dual-autoscroll-carousel.html` | Dual-column auto-scrolling image carousels + brand narrative | `dark-premium` `animated` |
| **Story v2** | `blocks/story/story-v2-founder-quote-card.html` | Founder photo + blockquote card | `clean-warm` `minimal` |
| **Story v3** | `blocks/story/story-v3-sticky-parallax-reveal.html` | Scroll-triggered parallax + brand manifesto reveal | `editorial-bold` `interactive` |

### Footer (4)

| Block | File | Layout | Style Tags |
|-------|------|--------|------------|
| **Footer v1** | `blocks/footer/footer-v1-cta-first-sms.html` | SMS signup CTA + social icons + column links | `clean-warm` `conversion` |
| **Footer v2** | `blocks/footer/footer-v2-editorial-mega-marquee.html` | Large editorial headline + marquee CTA strip | `dark-premium` `bold` `animated` |
| **Footer v3** | `blocks/footer/footer-v3-newsletter-top-columns.html` | Top email newsletter + multi-column links + payment icons | `clean-warm` `grid` |
| **Footer v4** | `blocks/footer/footer-v4-brand-story-accordion.html` | SVG wordmark + accordion sections + brand description | `editorial-bold` `interactive` |

### Collection Page Blocks (6)

| Block | File | Layout | Style Tags |
|-------|------|--------|------------|
| **Collection Hero v1** | `blocks/collection-hero/collection-hero-v1-banner-image.html` | Rounded banner image + collection title overlay | `clean-warm` `minimal` |
| **Collection Tabs v1** | `blocks/collection-tabs/collection-tabs-v1-sticky-category.html` | Sticky horizontal category tab bar | `clean-warm` `sticky` |
| **Collection Filter v1** | `blocks/collection-filter/collection-filter-v1-drawer-panel.html` | Side-sliding filter drawer panel | `clean-warm` `interactive` |
| **Collection Grid v1** | `blocks/collection-grid/collection-grid-v1-product-grid-content.html` | 4-column product grid + interspersed content cards | `clean-warm` `grid` `conversion` |
| **Collection Support v1** | `blocks/collection-support/collection-support-v1-category-slider.html` | Horizontal scrolling category support bar | `clean-warm` `interactive` |
| **Collection SEO v1** | `blocks/collection-seo/collection-seo-v1-expandable-text.html` | Expandable/collapsible SEO rich text block | `clean-warm` `minimal` |

### PDP Blocks (5)

| Block | File | Layout | Style Tags |
|-------|------|--------|------------|
| **PDP Hero v1** | `blocks/pdp-hero/pdp-hero-v1-gallery-info-ugc.html` | Left image gallery + right info card + UGC photos | `clean-warm` `split-layout` `conversion` |
| **PDP How It Works v1** | `blocks/pdp-howitworks/pdp-howitworks-v1-split-text-image.html` | Left text steps + right texture/lifestyle image | `clean-warm` `split-layout` |
| **PDP Results v1** | `blocks/pdp-results/pdp-results-v1-tabs-timeline-stats.html` | Tab switcher + before/after timeline + animated stats | `clean-warm` `data-driven` `interactive` |
| **PDP Recommend v1** | `blocks/pdp-recommend/pdp-recommend-v1-product-slider.html` | Recommended products horizontal slider | `clean-warm` `interactive` |
| **PDP Facts v1** | `blocks/pdp-facts/pdp-facts-v1-supplement-drawer.html` | Side-sliding supplement/ingredient facts panel | `clean-warm` `interactive` |

## Selection Protocol

When building a new ToC site, Claude should:

1. **Ask about brand type** — beauty, wellness, fashion, food, lifestyle
2. **Ask about style preference** — Clean & Warm, Dark & Premium, Editorial & Bold
3. **Determine required blocks** using this minimum set:
   - Announcement Bar (optional)
   - Nav (required)
   - Hero (required)
   - At least 1 product showcase
   - At least 1 trust/social proof element
   - CTA (required)
   - Footer (required)
4. **For collection pages** add: Collection Hero + Tabs + Filter + Grid
5. **For PDP** add: PDP Hero + at least 1 supporting section
6. **Match style tags** to user's aesthetic preference
7. **Read selected block files** to get the actual code
8. **Customize content** — replace `{{placeholders}}` with real content
9. **Apply tokens** — define `:root` variables matching chosen style

## Assembly Rules

### Homepage Structure Order
```
Announcement Bar (optional)
Nav
Hero
Trust Bar (optional)
Category (optional)
Products
Reviews (optional)
Process (optional)
Experts (optional)
Press (optional)
Story (optional)
CTA
Footer
```

### Collection Page Structure
```
Nav (reuse from homepage)
Collection Hero
Collection Tabs
Collection Filter + Collection Grid (side by side)
Collection Support (optional)
Collection SEO (optional)
Footer (reuse from homepage)
```

### PDP Structure
```
Nav (reuse from homepage)
PDP Hero (gallery + info)
Trust Bar (reuse from homepage, optional)
PDP How It Works (optional)
PDP Results (optional)
PDP Recommend (optional)
PDP Facts (optional, triggered by link in PDP Hero)
Footer (reuse from homepage)
```

### Token Setup
```html
<head>
  <!-- 1. Font imports -->
  <link href="https://fonts.googleapis.com/css2?family=..." rel="stylesheet">

  <style>
    /* 2. Token definition */
    :root { /* paste from design-tokens.md preset */ }

    /* 3. Base utilities (from base-utilities.md) */
    *, *::before, *::after { ... }
    .container { ... }
    .reveal { ... }
    /* etc. */
  </style>
</head>
```

### Content Customization
Each block uses `{{placeholder}}` syntax for customizable content:
- `{{phone}}`, `{{email}}` — contact info
- `{{logo_src}}` — brand logo path
- `{{headline}}`, `{{subtitle}}` — section text
- `{{image}}`, `{{alt}}` — media assets
- `{{cta_text}}`, `{{cta_url}}` — button content
- `{{price}}`, `{{compare_price}}` — pricing
- `{{rating}}`, `{{review_count}}` — star ratings
- `{{badge_text}}` — product badges (NEW, SALE, BESTSELLER)
- `{{add_to_cart_text}}` — add to cart button
- `{{subscription_price}}`, `{{subscription_interval}}` — subscribe & save

For repeating items (product cards, review cards), use numbered placeholders:
```
{{product_1_image}}, {{product_1_title}}, {{product_1_price}}
{{product_2_image}}, {{product_2_title}}, {{product_2_price}}
```

Replace all placeholders with real project content before final output.

### Responsive Handling
Each block includes its own responsive CSS. The standard breakpoints are:
- `<=1200px`: reduce columns (4->2, 3->2), adjust gaps
- `<=768px`: single column, hide secondary elements, stack layouts

### Dark Section Overrides
Blocks on dark backgrounds override section-header colors:
```css
.dark-section .section-tag { color: var(--color-primary); }
.dark-section .section-tag::before,
.dark-section .section-tag::after { background: var(--color-primary); }
.dark-section .section-title { color: var(--color-bg-white); }
.dark-section .section-subtitle { color: rgba(255,255,255,0.5); }
```

## Block Authoring Specification (MANDATORY)

**Every new or updated block MUST follow this spec exactly.** This ensures all blocks are interchangeable regardless of which project or session created them.

### 1. File Structure

```
blocks/{type}/{type}-v{N}-{layout-descriptor}.html
```

- `{type}` = block category (announcement, nav, megamenu, hero, trust, category, products, reviews, cta, process, experts, press, story, footer, collection-hero, collection-tabs, collection-filter, collection-grid, collection-support, collection-seo, pdp-hero, pdp-howitworks, pdp-results, pdp-recommend, pdp-facts, etc.)
- `{N}` = sequential version number within this type (v1, v2, v3...)
- `{layout-descriptor}` = 2-4 word slug describing the layout (e.g. `rotating-arrows`, `video-bg-product-card`, `subscribe-save-card`)
- New category? Create `blocks/{new-type}/` directory first

### 2. File Format & Header Comment Standard

Every `.html` file must follow this exact structure. **The header comment format is mandatory** — all blocks (including those created by parallel agents) must use this identical format to ensure cross-block consistency.

#### Header Comment (MANDATORY FORMAT)

```html
<!-- BLOCK: {type}-v{N}-{layout-descriptor}
     Section: {Human-readable section name}
     Layout: {1-2 line layout description}
     Tags: {style-tag-1} {style-tag-2} {style-tag-3}
     Tokens: {comma-separated list of all tokens used}
     Requires: {comma-separated list of shared utilities used}
     Responsive: {brief responsive behavior description} -->
```

**Example:**

```html
<!-- BLOCK: hero-v2-video-bg-product-card
     Section: Hero
     Layout: Full-viewport video background with dark overlay.
             Floating product card CTA anchored bottom-right.
     Tags: dark-premium video-bg conversion
     Tokens: --color-primary, --color-accent, --color-dark,
             --color-bg-white, --color-text-primary, --color-star,
             --font-heading, --font-body, --radius-card, --shadow-md,
             --transition-base
     Requires: container, reveal
     Responsive: Card repositioned at <=1200px; stacked layout,
             card full-width at <=768px -->
```

**Field rules:**
- `BLOCK:` — must match the filename (without `.html`)
- `Section:` — human-readable name, can include `/` for subcategory (e.g. `Products / Bestsellers`)
- `Layout:` — describe spatial arrangement, can span multiple lines (indent continuation with spaces)
- `Tags:` — 1-3 tags from the style tag vocabulary (Section 8)
- `Tokens:` — list every design token this block references, can span multiple lines
- `Requires:` — shared utilities this block depends on (from `base-utilities.md`)
- `Responsive:` — brief summary of breakpoint behavior

#### File Body Structure

```html
<!-- BLOCK: ... (header as above) -->

<style>
/* {type}-v{N}: {layout-descriptor} */
/* All CSS for this block, scoped to block-specific class names */
</style>

<!-- HTML content here -->

<script>
// Only if this block needs JS (carousels, filters, drawers, etc.)
// Wrap in IIFE to avoid global pollution:
(function() { 'use strict'; /* ... */ })();
</script>
```

#### Parallel Agent Dispatch Protocol (CRITICAL)

Subagents do NOT automatically read SKILL.md. They only follow what's in their prompt.
**Implicit references fail** — telling an agent "read file X and follow it" produces ~70% compliance.
**Explicit inline rules succeed** — spelling out the exact rule in the prompt produces ~99% compliance.

Therefore every agent prompt MUST include **all five sections below**, copied verbatim into the prompt body. Do NOT replace any section with "read the template" — agents skim reference files but obey inline instructions.

---

**Section A -- Template file (still required for file structure):**

```
Before writing any block code, read the template file at:
<SKILL_DIR>/blocks/_template.html
(where <SKILL_DIR> is the directory containing this SKILL.md file)
Follow its format EXACTLY — header comment structure, token names, CSS scoping rules, placeholder syntax, and responsive breakpoints. No variations.
```

---

**Section B -- Shared utility class mapping (MUST be inline):**

When converting source code to a block, source-specific utility classes must be mapped
to the skill's standard shared classes. Include this table in the prompt:

```
SHARED UTILITY CLASS MAPPING — use ONLY these class names for shared patterns:

Source pattern         -> Standard class name
---------------------------------------------
.label / .eyebrow     -> .section-tag
.h2 / .heading        -> .section-title
.sub / .subtitle      -> .section-subtitle
.label + .h2 + .sub   -> .section-header (wrapper)
.btn-teal / .btn-solid -> .btn-primary
.btn-outline           -> .btn-outline
.btn-ghost             -> .btn-ghost-white
.btn-white             -> .btn-white
.btn + .btn-cta        -> .btn-cta
.learn-more            -> .learn-more
.container             -> .container
.reveal                -> .reveal

ANY class name NOT in this list must be PREFIXED with the block identity.
NEVER use bare .label, .btn, .light, .dark, .card, .grid, .title in HTML.
If unsure whether a class is shared, PREFIX it — false prefix is safe, bare name is not.
```

---

**Section C -- Breakpoint rules (MUST be inline):**

```
BREAKPOINT RULES:
1. EXACTLY two @media blocks allowed: (max-width: 1200px) and (max-width: 768px)
2. NO other breakpoints (not 1024px, not 992px, not 480px, not 576px)
3. Header Responsive field MUST describe BOTH breakpoints if CSS has rules for both
   Bad:  "Responsive: 1-col, buttons stacked at <=768px"
   Good: "Responsive: Text narrowed at <=1200px; 1-col, buttons stacked at <=768px"
```

---

**Section D -- Header comment indentation rule (MUST be inline):**

```
HEADER COMMENT INDENTATION (count from column 1):
- "<!-- BLOCK:" starts at column 1
- Field names (Section/Layout/Tags/Tokens/Requires/Responsive) indented 5 SPACES
- Continuation lines indented exactly 13 SPACES (NOT aligned to value start)

Example (pipes show column 1):
|<!-- BLOCK: hero-v2-video-bg-product-card
|     Section: Hero
|     Layout: Full-viewport video background with dark
|             overlay. Floating product card CTA.
|     Responsive: Card repositioned at <=1200px; stacked
|             layout at <=768px -->

Count: "     " = 5 spaces before field name
       "             " = 13 spaces before continuation
```

---

**Section E -- Mandatory post-creation verification (MUST be inline):**

```
MANDATORY VERIFICATION — BLOCKING GATE:
After writing the block file, you MUST run these checks and print a results table.
Do NOT skip. Do NOT say "I was careful." Run the checks, report results.

1. Grep <style> for #[0-9A-Fa-f]{3,8} -> must be 0 CSS hex colors
2. Grep for old vars (--brand-red, --cta-orange, --neutral-bg, --text-dark, --text-light, --text-muted, --transition[^-]) -> must be 0
3. Grep for var(--color- or var(--font- -> must be >= 1 (block uses tokens)
4. Grep for bare .container{, .reveal{, .btn-primary{, .section-tag{ -> must be 0 or scoped
5. Count @media blocks -> must be exactly 2 (1200px + 768px)
6. If <script> exists, grep for (function() -> must be present (IIFE)
7. Grep for {{ -> must be >= 1 (uses placeholders)
8. Grep for BLOCK:, Section:, Layout:, Tags:, Tokens:, Requires:, Responsive: -> all 7 present
9. Verify all block-specific CSS classes use the same prefix matching the filename
10. Compare var(--*) in CSS against Tokens header field -> must match exactly

Print results as:
| Check | Result | Detail |
|-------|--------|--------|
| 1     | PASS   | 0 hex  |
| ...   | ...    | ...    |

ALL must PASS before the block is accepted.
```

---

**Why inline over reference:** Empirically, agents given an explicit mapping table (like the token conversion table) produce zero errors on that dimension. Agents told to "read file X for the rules" produce errors ~30% of the time because they skim rather than memorize. The cost of prompt verbosity is far lower than the cost of fixing non-compliant output.

### 3. Design Token Rules (STRICT)

**MUST use these exact token variable names — no aliases, no hardcoded values:**

#### Standard Tokens (shared with ToB)

| Token | Purpose | Example value |
|-------|---------|---------------|
| `--color-primary` | Main brand color | `#D4956A` |
| `--color-primary-dark` | Darker brand shade | `#B87D56` |
| `--color-accent` | CTA / action color | `#E85A3A` |
| `--color-accent-hover` | Accent hover state | `#D04E30` |
| `--color-dark` | Dark backgrounds | `#1A1A1A` |
| `--color-dark-lighter` | Slightly lighter dark | `#242424` |
| `--color-dark-card` | Dark card surfaces | `#1E1E1E` |
| `--color-bg-neutral` | Light section bg | `#FAF7F4` |
| `--color-bg-white` | White bg | `#FFFFFF` |
| `--color-text-primary` | Main body text | `#222222` |
| `--color-text-secondary` | Secondary text | `#666666` |
| `--color-text-muted` | Muted/helper text | `#999999` |
| `--font-heading` | Heading font stack | `'Playfair Display', serif` |
| `--font-body` | Body font stack | `'Inter', sans-serif` |
| `--shadow-sm` | Card shadow | `0 2px 8px rgba(0,0,0,0.08)` |
| `--shadow-md` | Hover shadow | `0 8px 24px rgba(0,0,0,0.12)` |
| `--shadow-lg` | Focus shadow | `0 16px 48px rgba(0,0,0,0.18)` |
| `--transition-base` | Default easing | `0.3s cubic-bezier(...)` |

#### ToC-Specific Tokens

| Token | Purpose | Example value |
|-------|---------|---------------|
| `--color-sale` | Promotional / sale red | `#E53935` |
| `--color-badge-bg` | Badge background | `#FF6B35` |
| `--color-badge-text` | Badge text color | `#FFFFFF` |
| `--radius-card` | Card border radius | `12px` |
| `--radius-button` | Button border radius | `8px` |
| `--color-star` | Filled star rating color | `#FFC107` |
| `--color-star-empty` | Empty star color | `#E0E0E0` |

**Allowed exceptions:**
- `rgba(255,255,255, 0.xx)` — structural white opacity on dark sections (NOT brand color)
- `rgba(0,0,0, 0.xx)` — structural black opacity for overlays/shadows
- Gradients combining tokens: `linear-gradient(135deg, var(--color-primary), var(--color-accent))`

**FORBIDDEN:**
- Any hex color (`#D4956A`, `#E85A3A`, etc.)
- Old variable names (`--brand-red`, `--cta-orange`, `--dark`, `--white`, `--neutral-bg`, `--text-dark`, `--text-light`, `--text-muted`, `--transition`)
- `color: red`, `background: white`, or any CSS named colors for themed elements

### 4. Shared Utilities (DO NOT redefine)

These classes are provided at project level via `base-utilities.md`. Blocks should **use them but never redefine them**:

- `.container` — max-width wrapper (1200px)
- `.reveal` / `.reveal.visible` — scroll-triggered fade-up animation
- `.section-header`, `.section-tag`, `.section-title`, `.section-subtitle` — section header pattern
- `.btn-primary`, `.btn-outline`, `.btn-white`, `.btn-ghost-white`, `.btn-cta` — button styles
- `.learn-more` — inline link with arrow
- `.noise-overlay` — grain texture

**This is the EXHAUSTIVE list.** Any class name not listed above is NOT a shared utility. In particular:
- `.label`, `.btn`, `.light`, `.dark`, `.h2`, `.h3`, `.sub` — these are NOT shared utilities
- `.section-label`, `.section-eyebrow` — these do NOT exist; the correct name is `.section-tag`
- When converting source code that uses project-specific utility classes (e.g. `.label`, `.btn-teal`), you MUST map them to the standard names above or replace with block-prefixed classes

If a block needs to **override** a shared utility in a specific context (e.g., dark section header), scope it:
```css
.my-block .section-tag { color: var(--color-primary); }
```

### 5. CSS Scoping

- All block-specific classes must be **namespaced to the block's wrapper class**
- Example: `.hero-v2-video`, `.hero-v2-card`, `.hero-v2-price` — all prefixed with the block identity
- Never use generic class names like `.card`, `.grid`, `.title` without a block prefix
- If two blocks use similar structures, they must still have distinct class names

### 6. Content Placeholders

Use `{{double_brace}}` syntax for all customizable content:

```
{{phone}}               — contact number
{{email}}               — contact email
{{logo_src}}            — logo image path
{{tag}}                 — section tag label
{{title}}               — section title
{{subtitle}}            — section subtitle
{{headline}}            — hero headline
{{image}}               — image src
{{alt}}                 — image alt text
{{cta_text}}            — button label
{{cta_url}}             — button link
{{icon_svg}}            — inline SVG icon
{{description}}         — descriptive text
{{price}}               — product price
{{compare_price}}       — original price (strikethrough)
{{rating}}              — star rating value
{{review_count}}        — number of reviews
{{badge_text}}          — badge label (NEW, SALE, etc.)
{{add_to_cart_text}}    — add-to-cart button text
{{subscription_price}}  — subscribe & save price
{{subscription_interval}} — subscription frequency
```

For repeating items (product cards, review cards), use numbered placeholders:
```
{{product_1_image}}, {{product_1_title}}, {{product_1_price}}
{{product_2_image}}, {{product_2_title}}, {{product_2_price}}
```

### 7. Responsive Rules

Every block MUST include responsive CSS for **exactly** two breakpoints — no more, no fewer:

```css
@media (max-width: 1200px) {
  /* 4-col -> 2-col, reduce image heights, adjust gaps */
}
@media (max-width: 768px) {
  /* Everything -> 1-col, hide secondary elements, stack layouts */
}
```

**FORBIDDEN breakpoints:** 1024px, 992px, 576px, 480px, or any other value.
If mobile needs further adjustment, fold it into the 768px rule.

**Header Responsive field** must describe the behavior at **both** breakpoints if CSS rules exist for both. Omitting the 1200px description when a 1200px media query exists is a spec violation.

### 8. Style Tags

Every variant must be tagged with 1-3 style labels from this vocabulary:

| Tag | Meaning |
|-----|---------|
| `clean-warm` | White bg, serif headings, soft rounded corners, warm palette, generous whitespace |
| `dark-premium` | Dark backgrounds, high contrast, gold/green accents, video, particles |
| `editorial-bold` | Black & white dominant, large typography, magazine layout, rich hover interactions |
| `glassmorphism` | Frosted glass / backdrop-filter effects |
| `interactive` | Rich hover/click interactions, carousels, drawers |
| `animated` | CSS animations, marquees, auto-scroll |
| `conversion` | CTA-focused, add-to-cart, subscribe |
| `trust-signal` | Reviews, certifications, expert endorsements |
| `video-bg` | Has video background or video content |
| `split-layout` | Two-column left/right layout |
| `grid` | Multi-column card grid |
| `process` | Step-by-step / how-it-works |
| `data-driven` | Stats, counters, comparison data |
| `bold` | Extra-large typography, high impact |
| `minimal` | Clean lines, maximum whitespace |
| `sticky` | Sticks on scroll |
| `megamenu` | Has mega menu dropdown |
| `layered` | Multiple visual layers / tiers |

New tags may be added but must be documented here first.

### 9. SKILL.md Catalog Update

After creating a new block, **you MUST add it to the Block Catalog table** in this file:

```markdown
| **{BlockName}** | `blocks/{type}/{type}-v{N}-{descriptor}.html` | {layout description} | `{tag1}` `{tag2}` |
```

And if it has a visual reference, add a description to the appropriate visual reference file.

### 10. Mandatory Post-Creation Verification (BLOCKING)

**A block is NOT complete until every check below has been RUN and PASSED.**
Do NOT skip this section. Do NOT claim "I was careful while writing" as a substitute.
This is a blocking gate — no catalog update, no "done" status, no moving to the next block until all checks pass.

**After writing a block file, you MUST execute these grep/search commands against the file and report each result:**

```
CHECK 1 -- No hardcoded hex in CSS:
  Grep the <style> section for: #[0-9A-Fa-f]{3,8}
  PASS: zero matches (ignoring HTML entity refs like &#x and SVG data URI encoded colors)
  FAIL: any CSS hex color found -> fix before proceeding

CHECK 2 -- No old/forbidden variable names:
  Grep for: --brand-red|--cta-orange|--neutral-bg|--text-dark|--text-light|--text-muted[^,]|--transition[^-]
  PASS: zero matches
  FAIL: old variable found -> replace with standard token

CHECK 3 -- Uses abstract tokens:
  Grep for: var(--color-|var(--font-|var(--shadow-|var(--transition-|var(--radius-|var(--color-star
  PASS: at least 1 match (block uses design tokens)
  FAIL: zero matches -> block is not tokenized

CHECK 4 -- No shared utility redefinition:
  Grep for class definitions: \.container\s*\{|\.reveal\s*\{|\.btn-primary\s*\{|\.btn-outline\s*\{|\.section-tag\s*\{|\.section-title\s*\{|\.section-subtitle\s*\{|\.section-header\s*\{
  PASS: zero matches OR all matches are scoped (e.g. .my-block .section-tag {})
  FAIL: bare redefinition found -> remove or scope it

CHECK 5 -- Exactly 2 breakpoints:
  Grep for: @media
  PASS: exactly 2 matches, one 1200px and one 768px
  FAIL: wrong count or wrong values -> fix

CHECK 6 -- JS in IIFE (if JS present):
  Grep for: (function()
  PASS: present if <script> tag exists, or no <script> tag
  FAIL: JS exists but no IIFE wrapper -> wrap it

CHECK 7 -- Placeholders used:
  Grep for: {{
  PASS: at least 1 match
  FAIL: zero matches -> content is hardcoded

CHECK 8 -- Header comment complete:
  Grep for: BLOCK:|Section:|Layout:|Tags:|Tokens:|Requires:|Responsive:
  PASS: all 7 fields present
  FAIL: missing field -> add it

CHECK 9 -- Class prefix consistency:
  Extract the block prefix from filename (e.g. hero-v2, products-v1, pdp-hero-v1)
  Grep all CSS class definitions and HTML class attributes
  PASS: all block-specific classes use the correct prefix
  FAIL: inconsistent prefix -> rename

CHECK 10 -- Tokens field accuracy:
  List all var(--*) references in <style> section
  Compare against Tokens field in header comment
  PASS: header lists exactly the tokens used (no extras, no missing)
  FAIL: mismatch -> update header
```

**Output format — you MUST print a verification table after each block:**

```
| Check | Result | Detail |
|-------|--------|--------|
| 1. No hardcoded hex | PASS | 0 matches |
| 2. No old variables | PASS | 0 matches |
| ... | ... | ... |
```

Any FAIL -> fix the issue -> re-run that check -> update table. Only when all 10 show PASS may you proceed to catalog update.

## Visual References

Detailed layout descriptions for each design style are in the `references/` directory. Read the relevant file when you need to match a specific aesthetic:

- `references/visual-ref-clean-warm.md` — Clean & Warm style (Love Wellness, Proper Health)
- `references/visual-ref-dark-premium.md` — Dark & Premium style (Biologica, Goodlifemeds)
- `references/visual-ref-editorial-bold.md` — Editorial & Bold style (OMR Beauty, Too Cool For School)

## Industry Presets

Pre-configured token sets and recommended block combinations for specific verticals:

- `industry-presets/beauty.md` — Beauty & skincare brands
- `industry-presets/wellness.md` — Health & wellness brands
- `industry-presets/fashion.md` — Fashion & apparel (reserved)
- `industry-presets/food.md` — Food & beverage (reserved)
- `industry-presets/lifestyle.md` — Lifestyle & home (reserved)

## Reference Files

- `design-tokens.md` — Token interface spec + preset examples (Clean Warm, Dark Premium, Editorial Bold)
- `base-utilities.md` — Shared CSS/JS patterns (container, reveal, buttons, star ratings, etc.)
- `blocks/_template.html` — Mandatory template for creating new blocks
- `blocks/` — All block HTML files organized by type
- `references/` — Visual reference descriptions per style variant
- `industry-presets/` — Vertical-specific token + block recommendations
