# Mirror Brand System & Asset Guide

This document defines the visual identity, logo suite, color tokens, and typography for **Mirror**. Mirror preserves the signature warm-stone, warm-ink, and warm-gold palette of the upstream platform while introducing Mirror's custom geometric prism mark, wordmarks, favicon, and social banners.

---

## Brand Identity

- **Name:** Mirror
- **Category:** Open-Source AI Marketing Platform for AI Search Visibility
- **Positioning:** *See how AI answers reflect your brand — and turn visibility signals into measurable growth.*
- **Visual Metaphor:** Two symmetrical geometric prism facets facing each other across a crisp vertical reflection axis, anchored by a luminous signature-gold focal diamond (`#E3B66A`).

---

## Brand Assets Directory

All production brand assets are committed directly in the repository:

| Asset | File Path | Usage |
|-------|-----------|-------|
| **Primary Mark (Light + Gold)** | `web/public/logo_light_gold.svg` | Primary app mark on light surfaces |
| **Primary Mark (Dark + Gold)** | `web/public/logo_dark_gold.svg` | Primary app mark on dark surfaces |
| **Monochrome Mark (Light)** | `web/public/logo_light.svg` | Single-tone mark for light surfaces |
| **Monochrome Mark (Dark)** | `web/public/logo_dark.svg` | Single-tone mark for dark surfaces & OpenGraph |
| **App Icon / Favicon** | `web/src/app/icon.svg` | Browser tab icon, PWA badge |
| **Docs Favicon** | `docs/favicon.svg` | Mintlify documentation browser favicon |
| **Docs Wordmark (Light)** | `docs/logo/light.svg` | Horizontal logo + wordmark for light headers |
| **Docs Wordmark (Dark)** | `docs/logo/dark.svg` | Horizontal logo + wordmark for dark headers |
| **Transactional Email Logo** | `web/public/email/logo-gold.png` | Transparent PNG logo for email headers |
| **GitHub / Social Banner** | `.github/assets/mirror-readme-banner.png` | 16:9 README hero & social sharing banner |

### Logo Usage Guidelines

- Maintain clearspace around the Mirror mark equal to at least **25% of the mark's width** on all sides.
- Use `logo_light_gold.svg` or `docs/logo/light.svg` on Warm Stone (`#F0EEEA`) or pure white (`#FFFFFF`) surfaces.
- Use `logo_dark_gold.svg` or `docs/logo/dark.svg` on Warm Ink (`#1C1A17`) or Deep Ink (`#13120F`) surfaces.
- Never stretch, skew, apply drop shadows, or recolor the gold focal diamond outside the approved token set.

---

## Color System (Preserved Tokens)

Mirror retains the exact CSS variable tokens defined in `web/src/app/globals.css` and `docs/mint.json`.

### Application — Light Theme (`:root` / `.light`)

| Token | Hex / Value | Role |
|-------|-------------|------|
| `--background` | `#F0EEEA` | Warm Stone page ground |
| `--card` | `#FFFFFF` | Elevated white surface cards |
| `--sidebar` | `#F8F6F2` | Off-white navigation rail |
| `--sidebar-hover` | `#EEEAE3` | Navigation hover state |
| `--foreground` / `--primary` | `#1C1A17` | Warm Ink primary text & primary actions |
| `--primary-foreground` | `#FAF8F4` | Text on primary dark buttons |
| `--secondary` / `--muted` | `#F2EFE9` | Subtle surface fills |
| `--muted-foreground` | `#6E685E` | Secondary / supporting copy |
| `--border` / `--input` | `#E2DED6` | Warm hairline dividers and inputs |
| `--gold` / `--ring` | `#E3B66A` | Signature gold accent, active indicator, focus ring |
| `--gold-foreground` | `#8A6420` | Accessible gold text on light ground (4.5:1+) |

### Application — Dark Theme (`.dark`)

| Token | Hex / Value | Role |
|-------|-------------|------|
| `--background` / `--sidebar` | `#1C1A17` | Warm Ink page ground & navigation rail |
| `--card` | `#13120F` | Deeper Warm Ink work surface |
| `--popover` | `#24221E` | Elevated floating menus & dialogs |
| `--foreground` | `#F4F1EA` | Warm Cream primary text |
| `--primary` | `#E2DDD3` | Primary light button surface |
| `--muted` / `--secondary` | `#262420` | Subtle dark surface fills |
| `--muted-foreground` | `#A8A196` | Secondary dark-mode copy |
| `--gold` / `--ring` | `#E3B66A` | Signature gold accent & focus ring |
| `--gold-foreground` | `#E8C98D` | Accessible gold text on dark ground |

### Documentation & Social Accent (`docs/mint.json` & OG)

| Token | Hex | Role |
|-------|-----|------|
| `colors.primary` | `#6366F1` | Docs primary accent (Indigo 500) |
| `colors.light` | `#A5B4FC` | Docs dark-mode accent (Indigo 300) |
| `colors.dark` | `#4338CA` | Docs hover/deep accent (Indigo 700) |
| `colors.anchors.to` | `#8B5CF6` | Anchor gradient end (Violet 500) |

---

## Typography

Loaded via `next/font/google` in `web/src/app/layout.tsx`:

- **Primary UI Sans:** `Inter` (`--font-inter`, default `--font-sans`)
- **Display / Headings:** `Plus Jakarta Sans` (`--font-jakarta`) & `Geist` (`--font-geist-sans`)
- **Code & Metrics:** `Geist Mono` (`--font-geist-mono`)

---

## White-Label & Custom Domain Configuration

To point Mirror at your own production domain:

1. Set `NEXT_PUBLIC_APP_URL=https://app.yourdomain.com` in `web/.env.local`.
2. Update `docs/mint.json` `logo.href`, `metadata.og:image`, and `footerSocials.website` to your domain.
3. Configure workspace-level white-labeling for agencies directly in the app under **Settings -> White Label** (see `docs/guides/white-label.mdx`).
