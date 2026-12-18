# DESIGN.md — ValantiData website

Visual rules for valantidata.com. Every new page or section must follow this file.
Do not invent new colours, fonts, sizes or components. If something is missing, extend this file first.

## 1. Brand in one line

Environmental compliance data for EU SMEs, built on lab-grade measurement discipline.
Tone: calm, precise, trustworthy. Plain words, no hype, no invented statistics.

## 2. Colours

| Token | Hex | Use |
|---|---|---|
| `ink-900` | `#0F1E1A` | Dark sections (header, hero, contact), primary text on light |
| `ink-950` | `#0A1512` | Footer background |
| `ink-800` | `#16302A` | Cards on dark backgrounds |
| `ink-700` | `#24443B` | Borders on dark backgrounds |
| `line-dark` | `#3A4D47` | Secondary button border on dark |
| `accent` | `#3FC1A0` | Primary buttons and highlights **on dark only** |
| `accent-deep` | `#0B6B58` | Accent text, links and icons **on light only** |
| `accent-deeper` | `#08503F` | Link hover on light |
| `text` | `#12201C` | Body text on light |
| `text-2` | `#2E3D39` | Long-form paragraphs on light |
| `text-muted` | `#44544F` | Secondary text on light |
| `text-on-dark` | `#F5F6F3` | Main text on dark |
| `muted-on-dark` | `#C9D6D1` | Secondary text on dark |
| `faint-on-dark` | `#8FA89F` | Small labels and footer text on dark |
| `bg` | `#F5F6F3` | Page background |
| `bg-alt` | `#E9EEEB` | Alternate light section |
| `surface` | `#FFFFFF` | Cards on light |
| `line` | `#DDE3E0` | Card borders on light |

Rules:
- Never use `accent` (#3FC1A0) for text on light backgrounds: it fails contrast. Use `accent-deep`.
- Primary button text on `accent` is always `ink-900`, never white.
- No gradients, no glows, no coloured shadows.

## 3. Typography

Self-hosted (no Google Fonts, for GDPR): `fonts/fonts.css` with WOFF2 files from Fontsource, latin + latin-ext subsets (OFL licences in `fonts/`).
```html
<link rel="stylesheet" href="fonts/fonts.css">
```

- Headings (`h1`–`h3`), logo, step numbers: **Space Grotesk**
- Everything else: **Inter**

| Role | Font | Size / line-height | Weight |
|---|---|---|---|
| H1 (hero) | Space Grotesk | 56px / 1.08 (38px on mobile) | 700 |
| H2 (section) | Space Grotesk | 40px / 1.15 (30px on mobile) | 700 |
| H3 (card) | Space Grotesk | 22px / 1.25 | 700 |
| Step number | Space Grotesk | 48px / 1 | 700, `accent-deep` |
| Eyebrow label | Inter | 14px, uppercase, letter-spacing 0.08em | 600 |
| Lead paragraph | Inter | 18–19px / 1.6 | 400 |
| Body | Inter | 16–17px / 1.6–1.7 | 400 |
| Card body | Inter | 15px / 1.6 | 400 |
| Small / footer | Inter | 13–14px | 400 |

## 4. Layout and spacing

- Content container: `max-width: 1200px; margin: 0 auto; padding-inline: 32px`.
- Section vertical padding: 88–96px (hero: 72px top, 104px bottom).
- Spacing steps: 4, 8, 12, 14, 16, 20, 24, 28, 32, 44, 48, 56, 72, 88, 96 px.
- Gaps inside cards: 12px. Between cards: 20px. Between step columns: 32px.
- Grids: `grid-template-columns: repeat(auto-fit, minmax(260px, 1fr))` (services) or `minmax(280px, 1fr)` (steps).
- Two-column rows use `display: flex; flex-wrap: wrap` so they stack on phones.
- Section rhythm: dark hero → light → `bg-alt` → light → dark contact → darkest footer.

## 5. Shape

| Element | Radius |
|---|---|
| Buttons | 8px |
| Cards (light) | 14px |
| Cards on dark, image frames | 16px |

Borders are 1px solid (`line` on light, `ink-700` on dark). No drop shadows.

## 6. Components

**Primary button** — `background: accent; color: ink-900; padding: 14px 24px; border-radius: 8px; font-weight: 600; font-size: 16px; text-decoration: none`. Only on dark backgrounds.

**Secondary button** — `border: 1px solid line-dark; color: text-on-dark; background: transparent;` same padding and radius, weight 500.

**Nav link** — 15px, `muted-on-dark`, no underline. The last nav item is a small primary button ("Book a call", padding 10px 18px).

**Service card** — `surface` background, `line` border, 14px radius, 28px padding. Contents: tag (Space Grotesk 14px 600, `accent-deep`) → H3 → 15px body in `text-muted`.

**Checklist card (on dark)** — `ink-800` background, `ink-700` border, 16px radius, 28px padding. Each row: 20px circle-check icon in `accent` + 16px text.

**Step** — big number (`01`, `02`, `03`) → H3 → body. No card around it.

**Eyebrow** — uppercase 14px label above an H1/H2, `accent` on dark, `accent-deep` on light.

**Photo frame** — 16px radius, aspect ratio 4/5, placeholder `#DDE5E1`.

## 7. Icons

- Inline SVG only, stroke style, 1.6–1.8px stroke, round caps and joins.
- Colour: `accent` on dark, `accent-deep` on light.
- Decorative icons get `aria-hidden="true"`. No emoji.

## 8. Logo

The site uses **C · Verified V**: the V of Valanti drawn as a check mark.

Logo C mark (28×28 viewBox; on dark: left stroke `#F5F6F3`, right stroke `#3FC1A0`; on light: `#12201C` and `#0B6B58`):

```html
<svg width="28" height="28" viewBox="0 0 28 28" aria-hidden="true">
  <path d="M3 6 L11.5 23" fill="none" stroke="#F5F6F3" stroke-width="4" stroke-linecap="round"/>
  <path d="M11.5 23 L25 4" fill="none" stroke="#3FC1A0" stroke-width="4" stroke-linecap="round"/>
</svg>
```

Wordmark: "ValantiData", Space Grotesk 700, letter-spacing −0.01em, 20px in the header; gap of 10px between mark and wordmark.
The mark alone, on an `ink-900` rounded square, is the favicon (inline SVG data URI in `<head>`).

## 9. Accessibility and responsiveness

- Text contrast at least 4.5:1 (3:1 for 24px+). Check every new colour pairing.
- Real `<a>` and `<button>` elements; touch targets at least 44px tall.
- Every page must work at 360px wide: rows wrap, headings shrink (see section 3), nothing scrolls sideways.
- Include `<meta name="viewport" content="width=device-width, initial-scale=1">`.

## 10. Content rules

- No lorem ipsum, invented numbers, fake testimonials or client logos.
- Missing facts go in as visible placeholders, e.g. `[PHONE]`.
- Only promise quality steps that are actually done. ValantiData is one person: no "second-person review" or "team" claims unless that becomes true.
- The company is not incorporated yet: write "ValantiData", never "ValantiData Ltd", and no registration number, until it is registered.
- State Mantas's experience accurately: 14+ years as a measurement scientist and lab quality professional, and ISO/IEC 17025 accreditation work as a separate point. No PhD title.
- Main services: packaging register reporting (EPR / GPAIS) first, CBAM reporting with supplier emissions second. Scope 3 and VSME only as a one-line "also on request". Add a service card only once it has a real client.
- CBAM: annual declarations (first due 30 Sept 2027 for 2026 imports); never write "quarterly reports", which ended with the transitional period.

## 11. Tech

- Plain HTML + CSS, no framework, no build step. Hosted on GitHub Pages with the `CNAME` file `valantidata.com`.
- Keep styles in one `<style>` block or a single `styles.css`; reuse the tokens above as CSS variables when the site grows beyond one page.
