# TPS Website Redesign — Design Spec
2026-11-29

## Overview

Full redesign of thepigletssatchel.ca. Covers all pages: homepage, shop, about, project pages, footer. The brief: modern, minimalist, art-as-colour. The existing site has paper textures, warm editorial tones, and a card-grid world layout. The redesign strips all of that back to white, lets the art provide all colour, and replaces the card grid with a magazine-style editorial scroll.

Scope: all pages in one pass (index.html, shop.html, about.html, project pages, shared nav/footer). Existing Stripe checkout logic, cart JS, and project page content are preserved — this is a reskin, not a rebuild of functionality.

---

## Design System

### Colours
- `--bg: #ffffff` — pure white, no texture, no paper
- `--ink: #111111` — primary text
- `--muted: #aaaaaa` — labels, descriptions, secondary text
- `--border: #eeeeee` — dividers, row separators

No IP-specific accent colours on the page. The art provides all colour. UI elements stay black, white, and gray throughout.

### Typography
- **Display:** Newsreader 300 (Google Fonts) — world titles, page headings
- **UI / Body:** DM Sans 300 (descriptions, body) and DM Sans 400 (labels, nav links, CTAs)
- No italic display treatment — Newsreader used upright at light weight

### CSS
`style.css` is replaced entirely. No legacy paper/texture variables carried forward. All new token set as above.

---

## Navigation

Sticky top bar, shared across all pages (copy-paste block per HTML file — no build system).

**Desktop:**
- Left: `THE PIGLET'S SATCHEL` — DM Sans 400, small-caps, tight letter-spacing, `--ink`
- Right: `Worlds · Shop · About` — DM Sans 300, uppercase, `--muted` at rest, `--ink` on hover
- Bottom: 1px solid `--border`
- Background: `rgba(255,255,255,0.95)` with `backdrop-filter: blur(8px)`

**Mobile:**
- Hamburger right of studio name
- Collapses to full-width drawer, three links stacked, large touch targets
- Cart icon removed — shop is a page, not a cart flow

---

## Homepage (index.html)

No hero section. Page opens directly into the worlds after the nav.

### World Entries

Each entry is a full-width row, **fixed height: 340px**. Text / image split 40% / 60%. Entries alternate direction:
- Odd entries (1, 3, 5): text left, image right
- Even entries (2, 4): image left, text right

**Text column** (vertically centred, padded 40px horizontal):
- Label: DM Sans 400, 0.6rem, 0.12em letter-spacing, uppercase, `--muted` — e.g. `THE SOFT DARK · LOOK`
- Title: Newsreader 300, 2.2rem, `--ink`
- Description: DM Sans 300, 0.8rem, `--muted`
- Link: `Explore →` — DM Sans 400, 0.68rem, uppercase, underlined with `--ink`

**Image column** (60% width, 340px height):
- `object-fit: contain` — full piece always shown, never cropped
- Background: `--bg` (white)
- Padding: 12px all sides — piece never touches row edge
- The piece floats in its space; white gaps from non-matching aspect ratios read as breathing room

**World order:**
1. Battle Fairies
2. The Unknown Familiar
3. The Jibbletts
4. The Soft Dark
5. Tales from the Middle

**Mobile:** The 40/60 split collapses to a single column. Image stacks above text. Text column drops padding to 20px horizontal. Full-width image shown at natural aspect ratio (no fixed row height on mobile — height is set by the image).

### Archive

Thin `1px --border` rule below the five worlds. Archive section in a two-column compact layout:
- Ruby & the Guardian (Sold Out badge)
- Second Edge Blades (On Hold badge)

Same white treatment. No colour, no texture. Smaller type scale than main worlds.

### Below the fold

No shop section. No commissions section on the homepage. These live on separate pages.

---

## Shop Page (shop.html)

Standalone. Same nav.

- Page heading: `Shop` — Newsreader 300
- Subheading: one-line descriptor — DM Sans 300, `--muted`
- Product grid: 3 columns desktop / 2 tablet / 1 mobile
- Each card: image at natural aspect ratio, name in DM Sans 400, price in DM Sans 300 `--muted`, `ADD TO CART` in DM Sans 400 uppercase small
- Existing Stripe checkout JS and cart logic preserved, reskinned only
- No category filter needed (single product line currently)

---

## About Page (about.html)

Same nav. Single column, max-width 640px, centred.

- Heading: Newsreader 300
- Body: DM Sans 300 — existing copy, no changes (copy is CK's call)
- Platform links at bottom: Instagram (TPS), YouTube, Etsy — plain DM Sans 400 text links, no icons, no buttons
- Thin `--border` rule separates links from body text

---

## Project Pages (softdark.html, tales.html, etc.)

Same nav shell. Existing content and image grid structure preserved. New CSS applied: white background, Newsreader titles, DM Sans body, no texture. No content changes.

---

## Footer

Shared across all pages.

- Left: `THE PIGLET'S SATCHEL` — DM Sans 400 small-caps, `--muted`
- Right: newsletter opt-in — email input + submit, DM Sans 300, no decoration
- Social row: Instagram (TPS), Instagram (SEB/personal), YouTube — plain text or minimal SVG icons, `--muted`
- Very bottom: Privacy · Terms — DM Sans 300, 0.7rem, `--muted`

---

## Pages in Scope

| Page | Action |
|---|---|
| index.html | Full HTML restructure + new CSS |
| shop.html | Reskin, preserve Stripe/cart logic |
| about.html | Reskin, preserve copy |
| projects/softdark.html | Reskin |
| projects/tales.html | Reskin |
| projects/hoptwice.html | Reskin (archived — Hop Twice dead) |
| projects/ruby.html | Reskin (archived — sold out) |
| projects/seb.html | Reskin (archived — on hold) |
| assets/css/style.css | Full replacement |
| Shared nav/footer block | New markup, applied to all pages |

## Out of Scope

- Stripe checkout logic and cart JS
- Page copy (CK's call)
- Domain / deployment config
- Dashboard, scripts, functions directories
