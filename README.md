# Kaizen AI Lab — Design System v1.0

**Brand:** Kaizen AI Lab (CVDH LLC)
**Website:** kaizenailab.com
**Purpose:** Copy/paste reference for Claude Design or any design tool to maintain visual consistency across all Kaizen assets.

---

## About This Brand

Kaizen AI Lab is an AI consulting firm that helps mid-market businesses ($5M–$100M revenue) implement AI the right way — with compliance built in, not bolted on. The current website (kaizenailab.com) is a multi-section marketing site built with Astro and Tailwind CSS. It uses a clean teal-and-gold palette over alternating light and dark sections, with full-bleed background images behind gradient overlays. The design is modern and confident but intentionally approachable — no dark-mode-dev-tool aesthetic, no overwhelming tech jargon. Think of it as a premium consulting firm that happens to be deeply technical, not a tech company trying to look professional. The brand voice is direct, warm, and a little witty. Headlines are punchy and human ("Everyone's Got an AI Guy. We're His."), body copy is clear and conversational, and the overall feel should land somewhere between a top-tier law firm site and a sharp SaaS landing page. Simple, clean, trustworthy — the kind of site a CEO or General Counsel would take seriously without needing a translator. When designing new pages or assets for Kaizen, lean toward whitespace, readable type, and restrained use of color. Let the teal and gold do the work. Avoid gradients-on-gradients, neon accents, or anything that screams "AI startup." We're operators who use AI, not AI people who discovered business.

---

## 1. Brand Identity

**Tagline:** "Everyone's Got an AI Guy. We're His."
**Overline:** "AI Consulting for Real Businesses"
**Voice:** Witty, no-BS, operator-level. We speak P&L, not jargon. Confident without being arrogant. Punchy headlines, clear body copy.
**Audience:** Mid-market businesses ($5M–$100M revenue, 10–200 employees)

---

## 2. Color Palette

### Primary Colors

| Name | Variable | Hex | RGB | Usage |
|------|----------|-----|-----|-------|
| **Dark Teal** | `--dark-teal` | `#3D7A9A` | rgb(61, 122, 154) | Primary brand color. Headers, icons, accent backgrounds, theme-color meta |
| **Primary Blue** | `--primary-blue` | `#63A0C1` | rgb(99, 160, 193) | Links, interactive elements, FAQ expand icons |
| **Light Teal** | `--light-teal` | `#8ADAEF` | rgb(138, 218, 239) | Gradient endpoint, highlights |
| **Soft Teal** | `--soft-teal` | `#ACD0C6` | rgb(172, 208, 198) | Subtle accents |

### Accent Colors

| Name | Variable | Hex | RGB | Usage |
|------|----------|-----|-----|-------|
| **Accent Gold** | `--accent-gold` | `#E49836` | rgb(228, 152, 54) | Primary CTA buttons, step numbers, team role labels, outline buttons |
| **Gold Hover** | `--accent-gold-hover` | `#C9832A` | rgb(201, 131, 42) | Button hover state |

### Neutral / Background Colors

| Name | Variable | Hex | RGB | Usage |
|------|----------|-----|-----|-------|
| **White** | `--bg-white` | `#FFFFFF` | rgb(255, 255, 255) | Page background, cards |
| **Alt Background** | `--bg-alt` | `#F7FAF9` | rgb(247, 250, 249) | Alternating section backgrounds (light mint-gray) |
| **Alt Background 2** | `--bg-alt2` | `#EAF3F1` | rgb(234, 243, 241) | Icon containers, subtle distinction areas |
| **Text Primary** | `--text-primary` | `#2A3A44` | rgb(42, 58, 68) | Body text, headings, footer background |
| **Text Light** | `--text-light` | `#5A7A8A` | rgb(90, 122, 138) | Secondary text, descriptions, nav links |
| **Border** | `--border` | `#E2E8F0` | rgb(226, 232, 240) | Card borders, dividers |

### Dark Section Colors (Hero / Feature Sections)

| Name | Hex | Usage |
|------|-----|-------|
| **Deep Navy** | `#0A0F1E` | Dark section backgrounds (Why Kaizen, FAQ) |
| **Navy Mid** | `#1A2744` | Gradient midpoint for dark sections |

### Gradients

```css
/* Hero gradient overlay (over background image) */
background: linear-gradient(180deg, rgba(10,15,30,0.7) 0%, rgba(61,122,154,0.65) 50%, rgba(42,58,68,0.75) 100%);

/* Brand gradient (buttons, icons, step indicators) */
--hero-gradient: linear-gradient(135deg, #3d7a9a 0%, #63a0c1 50%, #8adaef 100%);

/* Dark section gradient (Why Kaizen, FAQ) */
background: linear-gradient(135deg, #0a0f1e 0%, #1a2744 50%, #0a0f1e 100%);

/* Teal section gradient (Kaizen Colony, final CTA) */
background: linear-gradient(135deg, #3d7a9a 0%, #4a8fb3 100%);

/* Industry section overlay (over background image) */
background: linear-gradient(180deg, rgba(10,15,30,0.8) 0%, rgba(42,58,68,0.7) 50%, rgba(10,15,30,0.85) 100%);

/* Urgency section overlay */
background: linear-gradient(180deg, rgba(10,15,30,0.55) 0%, rgba(61,122,154,0.3) 50%, rgba(10,15,30,0.6) 100%);
```

### Glass / Frosted Elements

```css
/* Cards on dark backgrounds */
background: rgba(255,255,255,0.07);    /* Why Kaizen feature cards */
background: rgba(255,255,255,0.08);    /* Service tier cards */
background: rgba(255,255,255,0.10);    /* Industry tags */
background: rgba(255,255,255,0.12);    /* Kaizen Colony feature cards */

/* Borders on dark backgrounds */
border: 1px solid rgba(255,255,255,0.12);  /* Feature cards */
border: 1px solid rgba(255,255,255,0.15);  /* Service cards (with backdrop-blur) */
border: 1px solid rgba(255,255,255,0.20);  /* Industry tags, Colony cards */

/* Backdrop blur for service cards */
backdrop-filter: blur(4px);
```

---

## 3. Typography

### Font Stack

```css
font-family: Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
```

**Primary Font:** Inter (system fallbacks for performance)
**No secondary/display font** — Inter handles everything from body to headlines.

### Type Scale

| Element | Size | Weight | Line Height | Letter Spacing | Notes |
|---------|------|--------|-------------|----------------|-------|
| **H1 (Hero)** | 3rem / 3.2rem (md+) | 800 (extrabold) | 1.25 (tight) | — | Max-width 800px, centered, drop-shadow-sm |
| **H2 (Section)** | 2.25rem (4xl) | 800 (extrabold) | 2.5rem | — | Centered, uses `--text-primary` or white on dark |
| **H3 (Card)** | 1.125rem–1.25rem (lg–xl) | 800 (extrabold) | — | — | Card titles |
| **Overline** | 0.875rem (sm) | 700 (bold) | — | 2.5px | Uppercase, opacity 0.85–0.90, white on dark |
| **Body** | 1rem (base) | 400 (normal) | 1.625 (relaxed) | — | `--text-light` or white/80–85 on dark |
| **Body Large** | 1.125rem (lg) | 400 | 1.625 (relaxed) | — | Section intros, key paragraphs |
| **Small/Meta** | 0.875rem (sm) | 600 (semibold) | — | — | Dates, labels, "For: ..." tags |
| **XS/Badge** | 0.75rem (xs) | 700 (bold) | — | — | Tags, CEB badges |
| **Nav Links** | 0.875rem (sm) | 600 (semibold) | — | — | `--text-light`, hover: `--dark-teal` |

### Font Weight Reference

| Weight | Tailwind | Usage |
|--------|----------|-------|
| 400 | `font-normal` | Body text |
| 500 | `font-medium` | Dates, metadata |
| 600 | `font-semibold` | Nav links, stats labels, "For:" tags |
| 700 | `font-bold` | CTA buttons, FAQ questions, card subtitles |
| 800 | `font-extrabold` | All headings (H1–H3), stat numbers |

---

## 4. Layout & Spacing

### Container

```css
max-width: 1100px;    /* --max-w-[1100px] */
margin: 0 auto;
padding: 0 1.5rem;    /* px-6 */
```

### Section Rhythm

```css
padding: 5rem 0;      /* py-20 — standard section padding */
padding: 9rem 0 6rem;  /* Hero: pt-36 pb-24 */
```

### Grid System

- **4-column:** Services, process steps (`lg:grid-cols-4`)
- **3-column:** Pain cards, feature cards, stats, industry tags (`md:grid-cols-3`, `lg:grid-cols-3`)
- **2-column:** Assessments, team cards on tablet (`md:grid-cols-2`)
- **Gap:** `1.5rem` (gap-6) standard, `1rem` (gap-4) for compact grids

### Card Padding

| Type | Padding |
|------|---------|
| Standard card | `1.75rem` (p-7) |
| Large card (assessments) | `2.25rem` (p-9) |
| Process step | `2rem` (p-8) |
| Compact card (blog) | `1.5rem` (p-6) |

### Content Max-Widths

| Context | Width |
|---------|-------|
| Body text blocks | 720px |
| Urgency section text | 640px |
| Hero headline | 800px |
| Section subtitles | 42rem (672px) |
| Team bio card | 540px |

---

## 5. Components

### Buttons

#### Primary CTA (Gold)

```css
.btn-gold {
  background: #E49836;
  color: #FFFFFF;
  font-weight: 700;
  font-size: 1rem;
  padding: 0.875rem 2rem;
  border-radius: 0.5rem;
  letter-spacing: 0.5px;
  transition: all 0.2s;
}
.btn-gold:hover {
  background: #C9832A;
  transform: translateY(-2px);
}
```

#### Outline Button (Gold border)

```css
.btn-outline {
  color: #E49836;
  border: 2px solid #E49836;
  background: transparent;
  font-weight: 700;
  font-size: 0.875rem;
  padding: 0.75rem 1.75rem;
  border-radius: 0.5rem;
  letter-spacing: 0.5px;
}
.btn-outline:hover {
  background: #E49836;
  color: #FFFFFF;
  transform: translateY(-2px);
}
```

#### Ghost Button (White border, dark backgrounds)

```css
border: 2px solid rgba(255,255,255,0.4);
color: #FFFFFF;
font-weight: 700;
font-size: 0.875rem;
padding: 0.625rem 1.5rem;
border-radius: 0.5rem;
/* hover */
background: rgba(255,255,255,0.1);
```

### Cards

#### Light Background Card

```css
background: #FFFFFF;
border: 1px solid #E2E8F0;
border-radius: 0.75rem;   /* rounded-xl */
padding: 1.75rem;          /* p-7 */
transition: box-shadow 0.3s;
/* hover: shadow-lg */
```

#### Dark Background Card (Glass)

```css
background: rgba(255,255,255,0.07–0.12);
border: 1px solid rgba(255,255,255,0.12–0.20);
border-radius: 0.75rem;
padding: 1.75rem;
backdrop-filter: blur(4px);  /* optional, used on service cards */
```

### Icon Containers

#### Light Background

```css
display: inline-flex;
align-items: center;
justify-content: center;
width: 3.5rem;   /* w-14 h-14 */
height: 3.5rem;
border-radius: 1rem;  /* rounded-2xl */
background: #EAF3F1;  /* --bg-alt2 */
color: #3D7A9A;        /* --dark-teal */
```

#### Dark Background

```css
width: 3rem;      /* w-12 h-12 */
height: 3rem;
border-radius: 0.75rem;  /* rounded-xl */
background: rgba(61,122,154,0.3);
color: #FFFFFF;
```

#### Process Step Icon

```css
width: 4rem;      /* w-16 h-16 */
height: 4rem;
border-radius: 1rem;
background: var(--hero-gradient);  /* linear-gradient(135deg, #3d7a9a, #63a0c1, #8adaef) */
color: #FFFFFF;
box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1);
```

### Step Numbers

```css
width: 2rem;
height: 2rem;
border-radius: 9999px;  /* full circle */
background: #E49836;    /* accent gold */
color: #FFFFFF;
font-size: 0.875rem;
font-weight: 700;
```

### Navigation

```css
/* Header */
position: fixed;
background: rgba(255,255,255,0.97);
border-bottom: 1px solid #E2E8F0;
backdrop-filter: blur(4px);
height: 4rem;  /* h-16 */
z-index: 50;
/* Scroll shadow: shadow-md on scroll > 10px */

/* Logo */
height: 46px;
width: auto;

/* Nav links */
color: #5A7A8A;  /* --text-light */
font-size: 0.875rem;
font-weight: 600;
/* hover: #3D7A9A */
```

### FAQ Accordion

```css
/* Question */
font-size: 1.125rem;  /* text-lg */
font-weight: 700;
color: #FFFFFF;
padding: 1.25rem 2.5rem 1.25rem 0;  /* py-5 pr-10 */
border-bottom: 1px solid rgba(255,255,255,0.15);

/* Expand/collapse indicator */
content: "+";  /* "−" when expanded */
position: absolute;
right: 0;
color: #63A0C1;  /* --primary-blue */
font-size: 1.5rem;
font-weight: 300;

/* Answer */
max-height: 0 → scrollHeight (animated);
color: rgba(255,255,255,0.8);
font-size: 1rem;
line-height: 1.625;
```

---

## 6. Imagery

### Background Images

The site uses full-bleed background images with gradient overlays for hero and feature sections:

- **Hero:** `/images/hero-bg.jpg` — loaded eagerly, preloaded
- **Services:** `/images/process-bg.jpg`
- **Industries:** `/images/industries-bg.jpg`
- **Urgency:** `/images/urgency-bg.jpg`

All background images use `object-cover` and `w-full h-full` with gradient overlays on top.

### Photos

- **Don Ho headshot:** `/images/don-ho.jpg` — circular crop (7rem × 7rem), 3px gold border (`--accent-gold`), shadow
- **Logo:** `/logo.png` — 46px height in nav

### Image Treatment

- Lazy loading on all non-hero images
- `decoding="async"` on hero and urgency bg images
- No base64 embedded images (all served as files)

---

## 7. Section Pattern Library

The site alternates between these section patterns:

| Pattern | Background | Text Color |
|---------|-----------|------------|
| **White** | `#FFFFFF` | `--text-primary` / `--text-light` |
| **Alt (Mint Gray)** | `#F7FAF9` | `--text-primary` / `--text-light` |
| **Dark Navy** | Gradient `#0A0F1E → #1A2744 → #0A0F1E` | White / white-80–90% |
| **Photo Overlay** | Background image + dark gradient overlay | White / white-80–90% |
| **Teal** | Gradient `#3D7A9A → #4A8FB3` | White / white-85–90% |

### Alternation Pattern (Homepage)

1. Hero → Photo overlay (dark)
2. AI Gap → Alt background (mint)
3. Why Kaizen → Dark navy gradient
4. Process → White
5. Four Ways → Photo overlay (dark)
6. Assessments → Alt background (mint)
7. Industries → Photo overlay (dark)
8. Kaizen Colony → Teal gradient
9. Team → White
10. FAQ → Dark navy gradient
11. Blog → Alt background (mint)
12. Urgency → Photo overlay (dark)
13. Final CTA → Teal gradient

---

## 8. Border Radius Scale

| Token | Value | Usage |
|-------|-------|-------|
| `rounded` | 0.25rem | Badges, small tags |
| `rounded-lg` | 0.5rem | Buttons, industry tags |
| `rounded-xl` | 0.75rem | Cards, FAQ sections |
| `rounded-2xl` | 1rem | Icon containers (light) |
| `rounded-full` | 9999px | Step numbers, avatars |

---

## 9. Shadows

| Name | Value | Usage |
|------|-------|-------|
| `shadow-md` | `0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1)` | Nav on scroll, card hover (secondary) |
| `shadow-lg` | `0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1)` | Card hover state |
| `shadow-xl` | `0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1)` | Blog card hover |
| `drop-shadow-sm` | `drop-shadow(0 1px 1px rgb(0 0 0 / 0.05))` | Hero headline |

---

## 10. Animation & Transitions

```css
/* Standard transitions */
transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);         /* buttons, links */
transition: box-shadow 0.3s cubic-bezier(0.4, 0, 0.2, 1);  /* card hover */
transition: color 0.2s cubic-bezier(0.4, 0, 0.2, 1);       /* text color changes */

/* Hover lifts */
transform: translateY(-2px);   /* buttons */
transform: translateY(-4px);   /* blog cards (hover:-translate-y-1) */
transform: scale(1.02);        /* industry tags */

/* FAQ accordion */
transition: max-height 0.3s ease;

/* Scroll behavior */
html { scroll-behavior: smooth; }
```

---

## 11. Responsive Breakpoints

| Breakpoint | Width | Grid Changes |
|-----------|-------|--------------|
| **Base** | < 640px | Single column, stacked |
| **sm** | ≥ 640px | 2-column grids |
| **md** | ≥ 768px | 2–3 column grids, desktop nav visible, mobile nav hidden |
| **lg** | ≥ 1024px | 3–4 column grids |

---

## 12. Structured Data & SEO

### Meta Theme Color
```html
<meta name="theme-color" content="#3d7a9a">
```

### Key Schema Types Used
- Organization (with `knowsAbout` array)
- Person (Don Ho with legal credentials)
- ProfessionalService (×3 services)
- FAQPage
- WebSite + WebPage
- Article (blog posts) with author linking

---

## 13. Technical Stack

- **Framework:** Astro (with Tailwind CSS utility classes)
- **Hosting:** Cloudflare Pages
- **CSS Approach:** Tailwind utilities + CSS custom properties (`:root` variables)
- **Font Loading:** System font stack (Inter via system, no external font CDN)
- **Icons:** Inline SVG (Lucide icon style — 24×24 or 28×28, stroke-width 1.75–2)

---

## 14. Do's and Don'ts

### Do ✅
- Use teal/gold as the primary brand palette — never stray to random blues or oranges
- Maintain the alternating light/dark section rhythm
- Keep headlines extrabold (800) and body text relaxed line-height
- Use glass-morphism cards on dark backgrounds
- Keep max content width at 1100px
- Use gold for ALL primary CTAs
- Maintain whitespace — sections breathe with py-20

### Don't ❌
- Don't use pure black (`#000000`) — darkest color is `#0A0F1E`
- Don't use any font other than Inter
- Don't hardcode colors — always reference CSS variables
- Don't use flat backgrounds on photo sections — always layer gradient overlays
- Don't use font-weight below 400 or above 800
- Don't use rounded corners larger than `rounded-xl` on cards
- Don't break the gold = action, teal = identity color logic

---

*Design System v1.0 — Extracted from kaizenailab.com production site, April 2026*
