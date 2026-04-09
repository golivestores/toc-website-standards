# Design Tokens Specification

Every block references abstract tokens instead of hardcoded colors/fonts.
Define these at `:root` to control the entire visual identity of the site.

---

## Token Interface

All blocks in the ToC library depend on the following CSS custom properties.
A project **must** define every token listed below before using any block.

### Standard Tokens (shared with ToB)

| Token | Purpose |
|---|---|
| `--color-primary` | Brand primary color |
| `--color-primary-dark` | Darker shade of primary (hover states, borders) |
| `--color-accent` | Secondary / call-to-action color |
| `--color-accent-hover` | Accent hover state |
| `--color-dark` | Deepest dark (backgrounds, text on light) |
| `--color-dark-lighter` | Slightly lighter dark |
| `--color-dark-card` | Dark card / surface color |
| `--color-bg-neutral` | Light neutral background (sections, alternating rows) |
| `--color-bg-white` | Pure white or equivalent light surface |
| `--color-text-primary` | Main body text color |
| `--color-text-secondary` | Supplementary text (subtitles, descriptions) |
| `--color-text-muted` | De-emphasized text (captions, meta info) |
| `--font-heading` | Font family for headings (h1-h6) |
| `--font-body` | Font family for body text |
| `--shadow-sm` | Small elevation shadow |
| `--shadow-md` | Medium elevation shadow |
| `--shadow-lg` | Large elevation shadow |
| `--transition-base` | Default transition timing |
| `--color-primary-rgb` | Primary color as comma-separated RGB (for `rgba()`) |
| `--color-accent-rgb` | Accent color as comma-separated RGB (for `rgba()`) |

### ToC-Specific Tokens

These tokens are **required** for e-commerce blocks and have no ToB equivalent.

| Token | Purpose |
|---|---|
| `--color-sale` | Promotional red for sale prices and sale badges |
| `--color-badge-bg` | Product badge background (e.g. "NEW", "BEST SELLER") |
| `--color-badge-text` | Product badge text color |
| `--radius-card` | Card corner radius — DTC sites typically use more rounded corners than ToB |
| `--radius-button` | Button corner radius |
| `--color-star` | Filled star rating color (e.g. gold) |
| `--color-star-empty` | Empty / unfilled star color |

---

## Style Presets

Three pre-built token sets cover the most common DTC visual directions.
Pick the closest match to the brand, then fine-tune individual values.

---

### 1. Clean & Warm

**Representatives:** Love Wellness, Proper Health

White backgrounds, warm neutrals, serif headings, soft blush/coral palette.
Large rounded corners (12-16 px cards, 24-32 px buttons). Generous whitespace, airy feel. Gold stars.

```css
:root {
  /* ── Standard tokens ── */
  --color-primary: #E8B4B8;
  --color-primary-dark: #D4949A;
  --color-accent: #D4776B;
  --color-accent-hover: #C4675B;
  --color-dark: #2C2C2C;
  --color-dark-lighter: #3A3A3A;
  --color-dark-card: #333333;
  --color-bg-neutral: #FDF8F6;
  --color-bg-white: #FFFFFF;
  --color-text-primary: #2C2C2C;
  --color-text-secondary: #6B6B6B;
  --color-text-muted: #A0A0A0;
  --font-heading: 'Playfair Display', serif;
  --font-body: 'DM Sans', sans-serif;
  --shadow-sm: 0 2px 12px rgba(0,0,0,0.06);
  --shadow-md: 0 8px 30px rgba(0,0,0,0.08);
  --shadow-lg: 0 20px 60px rgba(0,0,0,0.12);
  --transition-base: 0.3s ease;
  --color-primary-rgb: 232, 180, 184;
  --color-accent-rgb: 212, 119, 107;

  /* ── ToC-specific tokens ── */
  --color-sale: #E53935;
  --color-badge-bg: #2C2C2C;
  --color-badge-text: #FFFFFF;
  --radius-card: 16px;
  --radius-button: 28px;
  --color-star: #F5A623;
  --color-star-empty: #E0E0E0;
}
```

---

### 2. Dark & Premium

**Representatives:** Biologica, Goodlifemeds

Deep dark backgrounds (#0A0A0A – #1A1A1A). High-contrast white text, rich green accent.
Sharp to medium corners (4-8 px). Video-heavy layouts, particle effects. Amber/gold stars.

```css
:root {
  /* ── Standard tokens ── */
  --color-primary: #00C853;
  --color-primary-dark: #00A844;
  --color-accent: #00E676;
  --color-accent-hover: #00C853;
  --color-dark: #0A0A0A;
  --color-dark-lighter: #141414;
  --color-dark-card: #111111;
  --color-bg-neutral: #1A1A1A;
  --color-bg-white: #FFFFFF;
  --color-text-primary: #FFFFFF;
  --color-text-secondary: rgba(255,255,255,0.7);
  --color-text-muted: rgba(255,255,255,0.4);
  --font-heading: 'Syne', sans-serif;
  --font-body: 'Inter', sans-serif;
  --shadow-sm: 0 2px 12px rgba(0,0,0,0.3);
  --shadow-md: 0 8px 30px rgba(0,0,0,0.4);
  --shadow-lg: 0 20px 60px rgba(0,0,0,0.5);
  --transition-base: 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  --color-primary-rgb: 0, 200, 83;
  --color-accent-rgb: 0, 230, 118;

  /* ── ToC-specific tokens ── */
  --color-sale: #FF5252;
  --color-badge-bg: var(--color-accent);
  --color-badge-text: #0A0A0A;
  --radius-card: 8px;
  --radius-button: 4px;
  --color-star: #FFB300;
  --color-star-empty: #333333;
}
```

---

### 3. Editorial & Bold

**Representatives:** OMR Beauty, Too Cool For School

Black-and-white dominant palette. Oversized bold sans-serif headings, minimal accent color (pops of red).
Sharp corners (0-4 px). Magazine-inspired editorial layout. High-contrast interactive hover states.

```css
:root {
  /* ── Standard tokens ── */
  --color-primary: #000000;
  --color-primary-dark: #000000;
  --color-accent: #FF3B30;
  --color-accent-hover: #E0342B;
  --color-dark: #000000;
  --color-dark-lighter: #111111;
  --color-dark-card: #0A0A0A;
  --color-bg-neutral: #F5F5F5;
  --color-bg-white: #FFFFFF;
  --color-text-primary: #000000;
  --color-text-secondary: #555555;
  --color-text-muted: #999999;
  --font-heading: 'Space Grotesk', sans-serif;
  --font-body: 'Inter', sans-serif;
  --shadow-sm: 0 1px 3px rgba(0,0,0,0.08);
  --shadow-md: 0 4px 12px rgba(0,0,0,0.10);
  --shadow-lg: 0 12px 36px rgba(0,0,0,0.14);
  --transition-base: 0.25s ease;
  --color-primary-rgb: 0, 0, 0;
  --color-accent-rgb: 255, 59, 48;

  /* ── ToC-specific tokens ── */
  --color-sale: #FF3B30;
  --color-badge-bg: #000000;
  --color-badge-text: #FFFFFF;
  --radius-card: 0px;
  --radius-button: 0px;
  --color-star: #000000;
  --color-star-empty: #CCCCCC;
}
```

---

## Extending with New Styles

Creating a custom style preset is straightforward:

1. **Copy** the preset closest to the target brand aesthetic.
2. **Adjust** individual token values — colors, fonts, border radii — to match the brand guidelines.
3. **All blocks automatically adapt** because every block references these abstract tokens rather than hardcoded values. No per-block edits are needed.

For example, a luxury skincare brand might start from *Clean & Warm*, swap the heading font to a geometric sans-serif, tighten the border radii, and shift the primary color toward champagne gold — all without touching a single block file.

---

## Usage Rules

1. **Blocks MUST only reference abstract tokens.** Never hardcode a color, font family, shadow, or radius inside a block. Always use `var(--token-name)`.
2. **Derived colors use `rgba()` with the `-rgb` tokens.** For example: `rgba(var(--color-primary-rgb), 0.15)` for a translucent primary overlay.
3. **New projects start by choosing or creating a token set.** Pick one of the three presets above, or create a custom set following the full token interface.
4. **Font imports are at project level, not inside blocks.** Add `<link>` or `@import` for Google Fonts (or self-hosted fonts) in the project's `<head>` or main stylesheet. Blocks assume the fonts are already loaded.
5. **ToC-specific tokens are required for e-commerce blocks.** Blocks such as product cards, star ratings, sale banners, and badge overlays depend on `--color-sale`, `--radius-card`, `--color-star`, and related tokens. Omitting them will cause visual fallback issues.
