# Coders Lab Design System Guidelines

Extracted from `https://coderslab.com/en` on 2026-12-09.

## 1. Assets

| Asset | File | Notes |
|---|---|---|
| Full-page reference screenshot | [homepage.png](../assets/homepage.png) | Captured after dismissing the cookie consent banner |
| Brand wordmark logo (SVG) | [logo.svg](../assets/logo.svg) | Light-on-dark wordmark (`#FFFFFF` + `#FCB832`, `viewBox="0 0 695.1 190.8"`) |
| Favicon | [favicon.ico](../assets/favicon.ico) | Site favicon (`image/x-icon`) |
| Design tokens (JSON) | [design-tokens.json](../assets/design-tokens.json) | Machine-readable color, typography, spacing, radius, and component tokens |

> **Asset rights notice:** The downloaded Coders Lab logo (`assets/logo.svg`) and favicon (`assets/favicon.ico`) are proprietary brand assets. Verify usage and redistribution rights before using them outside authorized workshop/demo contexts.

---

## 2. Colors

### Brand & Accent

| Token | Value | Usage |
|---|---|---|
| `colors.brand.primary` | `#FABA20` | Primary CTA buttons ("Download the handbook", "Take an aptitude test", "Send") |
| `colors.brand.primaryBanner` | `#F7B52F` | Highlighted full-width golden yellow section banners ("Coders Lab in numbers", "Do you need more information?", "Meet Coders Lab graduates") |
| `colors.brand.logoYellow` | `#FCB832` | "Lab" accent fill inside `assets/logo.svg` |
| `colors.brand.accent` | `#69CCEA` | Secondary sky-blue promotional banner ("Not sure which course is right for you?") |
| `colors.brand.dark` | `#2A3030` | Charcoal primary brand dark surface (header, dark pill CTAs, primary typography) |
| `colors.brand.success` | `#2EB8AC` | Teal/turquoise accent used in the contact section banner |
| `colors.brand.error` | `#FF0000` | Required field / validation error indicator |

### Backgrounds & Borders

| Token | Value | Usage |
|---|---|---|
| `colors.background.default` | `#FFFFFF` | Main page canvas, feature cards, FAQ rows, form card |
| `colors.background.light` | `#F3F3F3` | Footer bar and subtle surface backgrounds |
| `colors.background.header` | `rgba(42, 48, 48, 0.98)` | Sticky top navigation bar |
| `colors.border.default` | `#D7D7D7` | Form input borders |
| `colors.border.subtle` | `#CCCCCC` | Dividers, carousel indicators, subtle card outlines |

### Text

| Token | Value | Usage |
|---|---|---|
| `colors.text.primary` | `#2A3030` | Section headings, card titles, primary copy on light backgrounds |
| `colors.text.secondary` | `#4D4D4F` | Form input text and secondary descriptions |
| `colors.text.muted` | `#606060` | Supporting body text and captions |
| `colors.text.subtle` | `#808080` | Fine print and footer metadata |
| `colors.text.onDark` | `#FFFFFF` | Navigation links, hero headings, dark button labels, text on dark/teal surfaces |
| `colors.text.onPrimary` | `#2A3030` | High-contrast dark labels on `#FABA20` primary yellow buttons |

---

## 3. Typography

- **Body font (`typography.fontFamily.primary`):** `"Open Sans", sans-serif`
- **Heading & Navigation font (`typography.fontFamily.heading`):** `Ubuntu, sans-serif`
- **Custom fonts:** No self-hosted brand font files were served on the origin (only the slider icon font `revicons.woff` appears in `@font-face`). Load `Ubuntu` and `Open Sans` via your app's font pipeline or Google Fonts if desired, and verify licensing as needed.

### Weight Scale

| Token | Weight | Usage |
|---|---|---|
| `regular` | `400` | Body copy, navigation links, outlined header button |
| `medium` | `500` | Page `h1`, section `h2` headings, contact form submit button |
| `semibold` | `600` | Card `h3` headings, primary and dark pill CTA buttons |
| `bold` | `700` | Strong emphasis |

### Size Scale

| Token | Size | Line Height | Usage |
|---|---|---|---|
| `sm` | `14px` | `1.4` | Header nav links, header Contact button, form inputs |
| `base` | `16px` | `1.4` | Standard body paragraphs |
| `md` | `18px` | `1.2` | Primary & dark pill CTA button labels |
| `lg` | `24px` | `1.1` (`26.4px`) | Card `h3` titles |
| `xl` | `28px` (`27.87px`) | `1.1` (`30.66px`) | Hero `h1` heading |
| `2xl` | `36px` | `1.1` (`39.6px`) | Major section `h2` headings ("What makes us stand out?", "Why join IT courses?") |

---

## 4. Spacing

Base unit: **4px**

| Token | Value | Common Usage |
|---|---|---|
| `spacing.1` | `4px` | Tight inline gaps |
| `spacing.2` | `8px` | Small element spacing |
| `spacing.3` | `12px` | Vertical button padding, input padding |
| `spacing.4` | `16px` | Standard paragraph and form field spacing |
| `spacing.5` | `20px` | Horizontal compact button padding |
| `spacing.6` | `24px` | Card internal horizontal padding, input left padding |
| `spacing.8` | `32px` | Grid gutter between cards |
| `spacing.10` | `40px` | Wide CTA button horizontal padding |
| `spacing.12` | `48px` | Vertical section padding |

---

## 5. Border Radius

| Token | Value | Usage |
|---|---|---|
| `none` | `0px` | Full-width section bands and sticky header |
| `sm` | `5px` | Small badges and checkboxes |
| `md` | `10px` | Feature cards, testimonial card, top corners of card images (`10px 10px 0px 0px`) |
| `lg` | `15px` | Elevated contact form card |
| `input` | `25px` | Rounded pill-style text inputs (`Email*`, `Phone*`) |
| `pill` | `40px` | Standard CTA buttons (primary yellow, dark charcoal, header outline) |
| `full` | `50px` | Large form submit button ("Send") |
| `circle` | `50%` | Carousel prev/next arrows, graduate avatars, pagination dots |

---

## 6. Components

### Header & Navigation
- **Background:** `rgba(42, 48, 48, 0.98)` (dark charcoal bar across full viewport width).
- **Layout:** Coders Lab logo (`120x30px`) on the left, horizontal `Ubuntu` `14px` `#FFFFFF` navigation items in the center/left (`Courses`, `Work after course`, `Workshops`, `Stories of alumni`), and an outlined `Contact` pill button on the right (`border: 1px solid #FFFFFF`, `border-radius: 40px`, `padding: 0 20px`).

### Buttons
- **Primary CTA (on light backgrounds):** `#FABA20` background, `#2A3030` text, `2px solid #FABA20`, `border-radius: 40px`, `padding: 12px 30px`, `18px` `font-weight: 600`.
- **Dark CTA (on yellow or sky-blue banners):** `#2A3030` background, `#FFFFFF` text, `border-radius: 40px`, `padding: 12px 40px`, `18px` `font-weight: 600`.
- **Header Outline CTA:** Transparent background, `#FFFFFF` text, `1px solid #FFFFFF`, `border-radius: 40px`, `padding: 0 20px`, `14px` `font-weight: 400`.
- **Form Submit CTA:** Full-width `#FABA20` pill button (`border-radius: 50px`, `#FFFFFF` label, `font-weight: 500`).

### Inputs & Contact Form
- White rounded inputs (`#FFFFFF` background, `1px solid #D7D7D7`, `border-radius: 25px`, `padding: 12px 12px 12px 24px`, `height: 37px`, `14px` `#4D4D4F` text) housed inside a white rounded card (`border-radius: 15px`) over a teal banner.

### Cards & Section Banners
- **Feature cards:** Clean white 3-column grid cards with `10px` radius, optional top-rounded imagery (`10px 10px 0 0`), `Ubuntu` `24px` semibold heading, and `Open Sans` `16px` body text.
- **Full-width promo bands:** Alternating high-contrast golden yellow (`#F7B52F`), sky blue (`#69CCEA`), and teal banners paired with dark charcoal (`#2A3030`) CTA buttons to break up long white content sections.

---

## 7. Logo Usage

- Use [logo.svg](../assets/logo.svg) in the top-left header at approximately `120px × 30px` (aspect ratio `~3.64:1`).
- The saved SVG uses white (`#FFFFFF`) for `"Coders"` and golden yellow (`#FCB832`) for `"Lab"`, so it **must be placed on a dark background** (such as `#2A3030`).
- On light backgrounds (`#FFFFFF` or `#F3F3F3`), create an inverted variant that replaces `.st0 { fill: #FFF; }` with `#2A3030` while keeping `.st1 { fill: #FCB832; }`.
- Keep clear space around the wordmark and do not stretch or recolor the yellow accent.

---

## 8. Visual Style Summary

Coders Lab uses a bright, approachable, and structured visual identity built on crisp white content canvases punctuated by energetic full-width color bands in golden yellow (`#FABA20` / `#F7B52F`), sky blue (`#69CCEA`), and teal. A dark charcoal (`#2A3030`) navigation header, typography, and contrast buttons anchor the palette and keep high legibility across all sections. Generous pill-shaped buttons (`40px–50px` radius) and rounded inputs (`25px` radius) give the interface a friendly, modern EdTech feel. Pairing `Ubuntu` for headings and navigation with `Open Sans` for body copy keeps dense course and career information scannable and clear.
