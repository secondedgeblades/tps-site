# TPS Website Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the warm-paper textured TPS website with a pure white, minimalist editorial design where the art provides all colour.

**Architecture:** Static HTML files, no build system. New `style.css` replaces the existing one entirely — no Tailwind class usage in the redesigned HTML. All existing JS (cart, Stripe, lightbox, mobile menu) is preserved by keeping identical hook IDs and data attributes. Battle Fairies checkout moves from index.html to shop.html. Each page copy-pastes a shared nav/footer block.

**Tech Stack:** Static HTML, custom CSS, Google Fonts (Newsreader + DM Sans), Stripe embedded checkout, Cloudflare Pages (auto-deploy on git push to `main`).

---

## Local preview

Run from `tps-site/`:
```bash
python3 -m http.server 8000
```
Then open `http://localhost:8000`. Use this throughout — opening HTML files directly as `file://` paths will cause Stripe and fetch calls to fail.

---

## Task 1: Write new style.css

**Files:**
- Replace: `assets/css/style.css`

- [ ] **Step 1: Write the new style.css**

Replace the entire file with the following content. This handles every class used by the new HTML across all pages, plus all classes referenced by cart.js, shop.js, and shop-render.js.

```css
@import url('https://fonts.googleapis.com/css2?family=Newsreader:opsz,wght@6..72,300&family=DM+Sans:ital,wght@0,300;0,400&display=swap');

:root {
  --bg: #ffffff;
  --ink: #111111;
  --muted: #aaaaaa;
  --border: #eeeeee;
}

*, *::before, *::after { box-sizing: border-box; }
html { scroll-behavior: smooth; }

body {
  margin: 0;
  font-family: 'DM Sans', system-ui, sans-serif;
  font-weight: 300;
  background: var(--bg);
  color: var(--ink);
  -webkit-font-smoothing: antialiased;
}

h1, h2, h3, h4, h5, h6 {
  font-family: 'Newsreader', Georgia, serif;
  font-weight: 300;
  margin: 0;
  line-height: 1.1;
}

a { color: inherit; text-decoration: none; }
img { display: block; max-width: 100%; }

/* JS-toggled class — must stay */
.hidden { display: none !important; }

/* ===== NAV ===== */
.site-nav {
  position: sticky;
  top: 0;
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 40px;
  height: 56px;
  background: rgba(255,255,255,0.95);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--border);
}

.site-brand {
  font-family: 'DM Sans', sans-serif;
  font-weight: 400;
  font-size: 0.72rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--ink);
}

.site-links {
  display: flex;
  gap: 28px;
  align-items: center;
}

.site-links a {
  font-family: 'DM Sans', sans-serif;
  font-weight: 300;
  font-size: 0.7rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--muted);
  transition: color 0.15s;
}
.site-links a:hover { color: var(--ink); }

.nav-right {
  display: flex;
  align-items: center;
  gap: 20px;
}

/* Cart toggle — only present on shop.html */
.nav-cart-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  background: none;
  border: none;
  cursor: pointer;
  color: var(--muted);
  font-family: 'DM Sans', sans-serif;
  font-size: 0.7rem;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  transition: color 0.15s;
  padding: 0;
}
.nav-cart-btn:hover { color: var(--ink); }

.nav-cart-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 16px;
  height: 16px;
  background: var(--ink);
  color: var(--bg);
  border-radius: 50%;
  font-size: 0.55rem;
  font-weight: 400;
}

.nav-toggle {
  display: none;
  background: none;
  border: none;
  padding: 8px;
  cursor: pointer;
  color: var(--ink);
}

/* Mobile nav — #mobile-menu toggled by JS via .hidden */
#mobile-menu {
  position: fixed;
  top: 56px;
  left: 0;
  right: 0;
  z-index: 99;
  background: var(--bg);
  border-bottom: 1px solid var(--border);
  display: flex;
  flex-direction: column;
  padding: 8px 0 16px;
}
#mobile-menu a {
  font-family: 'DM Sans', sans-serif;
  font-weight: 300;
  font-size: 0.95rem;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  color: var(--ink);
  padding: 14px 32px;
  border-bottom: 1px solid var(--border);
}
#mobile-menu a:last-child { border-bottom: none; }

/* ===== WORLDS (index.html) ===== */
.worlds { margin: 0; }

.world-entry {
  display: flex;
  align-items: stretch;
  min-height: 340px;
  border-bottom: 1px solid var(--border);
}
.world-entry--flip { flex-direction: row-reverse; }

.world-text {
  width: 40%;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 48px 48px;
  border-right: 1px solid var(--border);
}
.world-entry--flip .world-text {
  border-right: none;
  border-left: 1px solid var(--border);
}

.world-label {
  font-family: 'DM Sans', sans-serif;
  font-weight: 400;
  font-size: 0.6rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--muted);
  margin: 0 0 10px;
}

.world-title {
  font-family: 'Newsreader', Georgia, serif;
  font-weight: 300;
  font-size: 2.2rem;
  color: var(--ink);
  margin: 0 0 10px;
}

.world-desc {
  font-family: 'DM Sans', sans-serif;
  font-weight: 300;
  font-size: 0.82rem;
  color: var(--muted);
  margin: 0 0 20px;
  line-height: 1.65;
}

.world-link {
  font-family: 'DM Sans', sans-serif;
  font-weight: 400;
  font-size: 0.68rem;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--ink);
  display: inline-block;
  border-bottom: 1px solid var(--ink);
  padding-bottom: 2px;
  transition: opacity 0.15s;
  align-self: flex-start;
}
.world-link:hover { opacity: 0.55; }

.world-image {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 12px;
  overflow: hidden;
}
.world-image img {
  max-width: 100%;
  max-height: 316px;
  width: auto;
  height: auto;
  object-fit: contain;
  display: block;
}

/* ===== ARCHIVE ===== */
.archive-section { padding: 56px 0 72px; }

.archive-rule {
  border: none;
  border-top: 1px solid var(--border);
  margin: 0 0 36px;
}

.archive-heading {
  font-family: 'DM Sans', sans-serif;
  font-weight: 400;
  font-size: 0.6rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--muted);
  text-align: center;
  margin: 0 0 36px;
}

.archive-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 32px;
  max-width: 480px;
  margin: 0 auto;
  padding: 0 32px;
}

.archive-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  text-align: center;
}

.archive-card img {
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: contain;
}

.archive-card-name {
  font-family: 'DM Sans', sans-serif;
  font-weight: 300;
  font-size: 0.75rem;
  color: var(--muted);
  margin: 0;
}

.archive-badge {
  font-family: 'DM Sans', sans-serif;
  font-weight: 400;
  font-size: 0.58rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  padding: 3px 8px;
  border: 1px solid var(--border);
  color: var(--muted);
  border-radius: 2px;
}

/* ===== SHOP PAGE ===== */
.shop-page-heading {
  padding: 72px 40px 56px;
  border-bottom: 1px solid var(--border);
}

.shop-page-heading h1 { font-size: 2.4rem; margin-bottom: 10px; }

.shop-page-heading p {
  font-family: 'DM Sans', sans-serif;
  font-weight: 300;
  font-size: 0.85rem;
  color: var(--muted);
  margin: 0;
}

.print-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1px;
  background: var(--border);
  border-bottom: 1px solid var(--border);
}

.print-card {
  background: var(--bg);
  display: flex;
  flex-direction: column;
}

.print-card-image {
  display: block;
  width: 100%;
  background: var(--bg);
  border: none;
  padding: 24px 24px 16px;
  cursor: pointer;
  position: relative;
  text-align: left;
}

.print-card-image img {
  width: 100%;
  height: auto;
  object-fit: contain;
}

.lb-zoom-hint {
  position: absolute;
  bottom: 10px;
  right: 14px;
  font-size: 0.65rem;
  color: var(--muted);
  opacity: 0;
  transition: opacity 0.15s;
}
.print-card-image:hover .lb-zoom-hint { opacity: 1; }

.print-card-body {
  padding: 0 24px 28px;
  display: flex;
  flex-direction: column;
  flex: 1;
}

.print-card-body h3 {
  font-family: 'DM Sans', sans-serif;
  font-weight: 400;
  font-size: 0.9rem;
  color: var(--ink);
  margin: 0 0 4px;
}

.print-size {
  font-family: 'DM Sans', sans-serif;
  font-size: 0.72rem;
  color: var(--muted);
  margin: 0 0 4px;
}

.print-price {
  font-family: 'DM Sans', sans-serif;
  font-weight: 400;
  font-size: 1rem;
  color: var(--ink);
  margin: 0 0 4px;
}

.print-currency {
  font-size: 0.7rem;
  font-weight: 300;
  color: var(--muted);
}

.print-shipping-info {
  font-family: 'DM Sans', sans-serif;
  font-size: 0.7rem;
  color: var(--muted);
  margin: 0 0 18px;
  line-height: 1.5;
}

.print-card-actions {
  display: flex;
  gap: 8px;
  margin-top: auto;
}

/* Buttons — used by cart JS (.add-to-cart-btn, .buy-btn, .cart-checkout-btn) */
.concept-button {
  font-family: 'DM Sans', sans-serif;
  font-weight: 400;
  font-size: 0.68rem;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  padding: 10px 16px;
  border-radius: 2px;
  border: 1px solid var(--ink);
  cursor: pointer;
  transition: background 0.15s, color 0.15s;
  display: inline-block;
  text-align: center;
  white-space: nowrap;
}
.concept-button.dark { background: var(--ink); color: var(--bg); }
.concept-button.dark:hover { background: #333; border-color: #333; }
.concept-button.light { background: var(--bg); color: var(--ink); }
.concept-button.light:hover { background: #f5f5f5; }

/* ===== CART DRAWER ===== */
.cart-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.25);
  z-index: 199;
}

.cart-drawer {
  position: fixed;
  top: 0;
  right: 0;
  bottom: 0;
  width: 380px;
  max-width: 100vw;
  background: var(--bg);
  z-index: 200;
  display: flex;
  flex-direction: column;
  border-left: 1px solid var(--border);
  overflow-y: auto;
}

.cart-drawer-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 24px;
  border-bottom: 1px solid var(--border);
  position: sticky;
  top: 0;
  background: var(--bg);
}

.cart-drawer-title {
  font-family: 'DM Sans', sans-serif;
  font-weight: 400;
  font-size: 0.75rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--ink);
}

.cart-close-btn {
  background: none;
  border: none;
  cursor: pointer;
  color: var(--muted);
  padding: 4px;
  display: flex;
  transition: color 0.15s;
}
.cart-close-btn:hover { color: var(--ink); }

.cart-empty {
  padding: 48px 24px;
  text-align: center;
  color: var(--muted);
}

.cart-empty p {
  font-size: 0.85rem;
  margin-bottom: 12px;
}

.cart-item-list { flex: 1; padding: 16px 24px; }

.cart-footer {
  padding: 20px 24px;
  border-top: 1px solid var(--border);
  position: sticky;
  bottom: 0;
  background: var(--bg);
}

.shipping-progress-wrap { margin-bottom: 16px; }

.shipping-progress-track {
  height: 2px;
  background: var(--border);
  margin-bottom: 6px;
  border-radius: 1px;
}

.shipping-progress-bar {
  height: 2px;
  background: var(--ink);
  border-radius: 1px;
  transition: width 0.3s ease;
}

.shipping-progress-label {
  font-family: 'DM Sans', sans-serif;
  font-size: 0.7rem;
  color: var(--muted);
  margin: 0;
}

.cart-subtotal-row {
  display: flex;
  justify-content: space-between;
  font-family: 'DM Sans', sans-serif;
  font-size: 0.85rem;
  margin-bottom: 6px;
}

.cart-shipping-note {
  font-family: 'DM Sans', sans-serif;
  font-size: 0.7rem;
  color: var(--muted);
  margin: 0 0 16px;
  line-height: 1.4;
}

.cart-checkout-btn { width: 100%; padding: 14px; font-size: 0.72rem; }

.cart-error {
  font-family: 'DM Sans', sans-serif;
  font-size: 0.7rem;
  color: #c44;
  margin: 8px 0 0;
  text-align: center;
}

/* inline-link used by cart empty state */
.inline-link {
  font-family: 'DM Sans', sans-serif;
  font-size: 0.8rem;
  color: var(--ink);
  border-bottom: 1px solid var(--ink);
  padding-bottom: 1px;
  display: inline-block;
}

/* ===== CHECKOUT MODAL ===== */
.co-overlay {
  position: fixed;
  inset: 0;
  z-index: 300;
  display: flex;
  align-items: center;
  justify-content: center;
}

.co-backdrop {
  position: absolute;
  inset: 0;
  background: rgba(0,0,0,0.5);
}

.co-panel {
  position: relative;
  background: var(--bg);
  width: min(640px, 95vw);
  max-height: 90vh;
  overflow-y: auto;
  border-radius: 2px;
}

.co-close {
  position: absolute;
  top: 12px;
  right: 12px;
  background: none;
  border: none;
  cursor: pointer;
  color: var(--muted);
  z-index: 1;
  display: flex;
  padding: 4px;
  transition: color 0.15s;
}
.co-close:hover { color: var(--ink); }

.co-loading {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 16px;
  padding: 64px 24px;
  color: var(--muted);
  font-size: 0.85rem;
}

.co-spinner {
  width: 24px;
  height: 24px;
  border: 2px solid var(--border);
  border-top-color: var(--ink);
  border-radius: 50%;
  animation: spin 0.7s linear infinite;
}

@keyframes spin { to { transform: rotate(360deg); } }

/* ===== LIGHTBOX ===== */
.lb-overlay {
  position: fixed;
  inset: 0;
  z-index: 400;
  display: flex;
  align-items: center;
  justify-content: center;
}

.lb-backdrop {
  position: absolute;
  inset: 0;
  background: rgba(0,0,0,0.88);
  cursor: pointer;
}

.lb-content {
  position: relative;
  z-index: 1;
}

.lb-content img {
  max-width: 90vw;
  max-height: 90vh;
  object-fit: contain;
  display: block;
}

.lb-close {
  position: fixed;
  top: 16px;
  right: 20px;
  z-index: 2;
  background: none;
  border: none;
  cursor: pointer;
  color: rgba(255,255,255,0.75);
  display: flex;
  padding: 4px;
  transition: color 0.15s;
}
.lb-close:hover { color: #fff; }

/* ===== ABOUT PAGE ===== */
.about-page {
  max-width: 640px;
  margin: 0 auto;
  padding: 72px 40px 96px;
}

.about-page h1 { font-size: 2.4rem; margin-bottom: 40px; }

.about-page p {
  font-family: 'DM Sans', sans-serif;
  font-size: 0.95rem;
  font-weight: 300;
  line-height: 1.8;
  color: var(--ink);
  margin: 0 0 20px;
}

.about-links {
  margin-top: 56px;
  padding-top: 36px;
  border-top: 1px solid var(--border);
  display: flex;
  gap: 28px;
  flex-wrap: wrap;
}

.about-links a {
  font-family: 'DM Sans', sans-serif;
  font-weight: 400;
  font-size: 0.72rem;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--ink);
  border-bottom: 1px solid var(--ink);
  padding-bottom: 2px;
  transition: opacity 0.15s;
}
.about-links a:hover { opacity: 0.55; }

/* ===== PROJECT PAGES ===== */
.project-page {
  max-width: 900px;
  margin: 0 auto;
  padding: 56px 40px 96px;
}

.project-page h1 {
  font-size: 2.6rem;
  margin-bottom: 16px;
}

.project-page .project-desc {
  font-family: 'DM Sans', sans-serif;
  font-weight: 300;
  font-size: 0.9rem;
  color: var(--muted);
  margin: 0 0 48px;
  line-height: 1.6;
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2px;
  background: var(--border);
  margin-bottom: 64px;
}

.project-grid-item {
  background: var(--bg);
  overflow: hidden;
  cursor: pointer;
}

.project-grid-item img {
  width: 100%;
  height: auto;
  object-fit: contain;
  display: block;
  transition: opacity 0.2s;
}
.project-grid-item:hover img { opacity: 0.85; }

/* ===== FOOTER ===== */
.site-footer {
  border-top: 1px solid var(--border);
  padding: 40px 40px 0;
}

.footer-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 32px;
  flex-wrap: wrap;
  padding-bottom: 32px;
}

.footer-brand {
  font-family: 'DM Sans', sans-serif;
  font-weight: 400;
  font-size: 0.65rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--muted);
}

.footer-newsletter {
  display: flex;
  gap: 10px;
  align-items: center;
}

.footer-newsletter input {
  font-family: 'DM Sans', sans-serif;
  font-weight: 300;
  font-size: 0.8rem;
  color: var(--ink);
  background: none;
  border: none;
  border-bottom: 1px solid var(--border);
  padding: 6px 0;
  outline: none;
  width: 220px;
  transition: border-color 0.15s;
}
.footer-newsletter input::placeholder { color: var(--muted); }
.footer-newsletter input:focus { border-bottom-color: var(--ink); }

.footer-newsletter button {
  font-family: 'DM Sans', sans-serif;
  font-weight: 400;
  font-size: 0.65rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--muted);
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
  transition: color 0.15s;
}
.footer-newsletter button:hover { color: var(--ink); }

.footer-socials {
  display: flex;
  gap: 18px;
  align-items: center;
}
.footer-socials a {
  color: var(--muted);
  display: flex;
  transition: color 0.15s;
}
.footer-socials a:hover { color: var(--ink); }

.footer-bottom {
  border-top: 1px solid var(--border);
  padding: 16px 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-family: 'DM Sans', sans-serif;
  font-size: 0.65rem;
  color: var(--muted);
}
.footer-bottom a { color: var(--muted); transition: color 0.15s; }
.footer-bottom a:hover { color: var(--ink); }

/* ===== BUNDLE CARD ===== */
.bundle-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  padding: 32px 32px;
  border-top: 1px solid var(--border);
  background: var(--bg);
  flex-wrap: wrap;
}

.bundle-card-copy h3 {
  font-family: 'DM Sans', sans-serif;
  font-weight: 400;
  font-size: 1rem;
  margin: 0 0 6px;
}

.bundle-card-copy p {
  font-family: 'DM Sans', sans-serif;
  font-weight: 300;
  font-size: 0.8rem;
  color: var(--muted);
  margin: 0;
}

.panel-kicker {
  font-family: 'DM Sans', sans-serif;
  font-weight: 400;
  font-size: 0.6rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--muted);
  margin: 0 0 6px;
}

.bundle-price {
  font-family: 'DM Sans', sans-serif;
  font-weight: 400;
  font-size: 1.1rem;
  color: var(--ink);
  margin: 0 0 12px;
}

.bundle-savings {
  font-size: 0.72rem;
  font-weight: 300;
  color: var(--muted);
  margin-left: 6px;
}

.shipping-note {
  font-family: 'DM Sans', sans-serif;
  font-weight: 300;
  font-size: 0.72rem;
  color: var(--muted);
  padding: 20px 32px 32px;
  border-top: 1px solid var(--border);
  margin: 0;
}

/* ===== SHOP-RENDER JS OUTPUT ===== */
.shop-catalog-section {
  padding: 56px 40px 72px;
  border-top: 1px solid var(--border);
}
.shop-catalog-section h2 {
  font-size: 1.1rem;
  margin-bottom: 32px;
  font-weight: 300;
}

#shop-catalog-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.shop-product-card {
  display: flex;
  flex-direction: column;
  color: var(--ink);
  text-decoration: none;
  gap: 8px;
  transition: opacity 0.15s;
}
.shop-product-card:hover { opacity: 0.75; }
.shop-product-card img { width: 100%; height: auto; object-fit: contain; }

.shop-product-meta {
  font-family: 'DM Sans', sans-serif;
  font-size: 0.6rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--muted);
}

.shop-product-card span {
  font-family: 'DM Sans', sans-serif;
  font-size: 0.82rem;
  font-weight: 400;
  color: var(--ink);
}

.shop-product-card small {
  font-family: 'DM Sans', sans-serif;
  font-size: 0.72rem;
  color: var(--muted);
}

/* ===== MOBILE ===== */
@media (max-width: 768px) {
  .site-nav { padding: 0 20px; }
  .site-links { display: none; }
  .nav-toggle { display: flex; }

  /* Worlds: stack image above text */
  .world-entry,
  .world-entry--flip {
    flex-direction: column !important;
    min-height: auto;
  }

  .world-text {
    width: 100%;
    padding: 28px 20px 24px;
    border-right: none !important;
    border-left: none !important;
    border-bottom: 1px solid var(--border);
    order: 2;
  }

  .world-image {
    padding: 20px;
    order: 1;
  }

  .world-image img { max-height: none; width: 100%; }

  .archive-grid { padding: 0 20px; gap: 20px; }

  .print-grid { grid-template-columns: 1fr; }

  .shop-page-heading { padding: 40px 20px 32px; }

  .about-page { padding: 48px 20px 64px; }

  .project-page { padding: 40px 20px 64px; }
  .project-grid { grid-template-columns: repeat(2, 1fr); }

  .footer-inner { flex-direction: column; align-items: flex-start; gap: 24px; }
  .footer-newsletter input { width: 160px; }

  #shop-catalog-grid { grid-template-columns: repeat(2, 1fr); }

  .site-footer { padding: 32px 20px 0; }
}

@media (max-width: 480px) {
  .world-title { font-size: 1.75rem; }
  .project-grid { grid-template-columns: 1fr; }
  #shop-catalog-grid { grid-template-columns: 1fr; }
}
```

- [ ] **Step 2: Verify CSS loads without errors**

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`. Open DevTools console. Confirm zero CSS errors. The page will look broken (old HTML, new CSS) — that is expected at this stage.

- [ ] **Step 3: Commit**

```bash
cd /path/to/tps-site
git add assets/css/style.css
git commit -m "design: replace style.css with new minimal white design system"
```

---

## Task 2: Rewrite index.html

**Files:**
- Replace: `index.html`

The new index.html has: nav, mobile nav, worlds (5 entries, alternating), archive (Ruby + SEB), footer, lightbox. No cart, no Stripe, no shop section. The `cart.js` and `shop.js` scripts move to shop.html in Task 3 — remove them here.

- [ ] **Step 1: Replace index.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>The Piglet's Satchel | Strange work, carefully made.</title>
  <meta name="description" content="The Piglet's Satchel is a one-person studio making sketch-based characters, limited prints, and worlds worth wandering through.">
  <meta property="og:title" content="The Piglet's Satchel | Strange work, carefully made.">
  <meta property="og:description" content="Sketch-based characters, limited prints, and worlds worth wandering through.">
  <meta property="og:image" content="https://thepigletssatchel.ca/assets/images/logo-v3.png">
  <meta property="og:url" content="https://thepigletssatchel.ca/">
  <meta property="og:type" content="website">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="The Piglet's Satchel">
  <meta name="twitter:description" content="Strange work, carefully made.">
  <meta name="twitter:image" content="https://thepigletssatchel.ca/assets/images/logo-v3.png">
  <link rel="icon" type="image/png" href="assets/images/logo-v3.png">
  <link rel="stylesheet" href="assets/css/style.css?v=4.0">
</head>
<body>

<!-- NAV -->
<header class="site-nav">
  <a href="index.html" class="site-brand">The Piglet's Satchel</a>
  <nav class="site-links" aria-label="Primary navigation">
    <a href="#worlds">Worlds</a>
    <a href="shop.html">Shop</a>
    <a href="about.html">About</a>
  </nav>
  <button class="nav-toggle" id="menu-toggle" aria-label="Toggle menu" aria-expanded="false">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" aria-hidden="true">
      <path d="M4 7h16M4 12h16M4 17h16"/>
    </svg>
  </button>
</header>

<nav id="mobile-menu" class="hidden" aria-label="Mobile navigation">
  <a href="#worlds">Worlds</a>
  <a href="shop.html">Shop</a>
  <a href="about.html">About</a>
</nav>

<!-- WORLDS -->
<main id="worlds" class="worlds">

  <!-- 1: Battle Fairies — text left, image right -->
  <article class="world-entry">
    <div class="world-text">
      <p class="world-label">Battle Fairies &nbsp;·&nbsp; Buy</p>
      <h2 class="world-title">Battle Fairies</h2>
      <p class="world-desc">Sketched fairies with large weapons. Limited run prints on shimmer paper.</p>
      <a href="shop.html" class="world-link">Shop prints →</a>
    </div>
    <div class="world-image">
      <img src="assets/images/battle-fairies/bf-cat-lady.jpg" alt="Battle Fairies — Cat Lady" class="lb-trigger" data-src="assets/images/battle-fairies/bf-cat-lady.jpg" data-alt="Battle Fairies — Cat Lady" style="cursor:zoom-in;">
    </div>
  </article>

  <!-- 2: The Unknown Familiar — image left, text right -->
  <article class="world-entry world-entry--flip">
    <div class="world-text">
      <p class="world-label">The Unknown Familiar &nbsp;·&nbsp; Watch</p>
      <h2 class="world-title">The Unknown Familiar</h2>
      <p class="world-desc">A young woman reconnecting with an old and unusual friend.</p>
      <a href="https://www.youtube.com/channel/UCoem17n8G0htUS-azRIpjow" class="world-link" target="_blank" rel="noopener">Watch on YouTube →</a>
    </div>
    <div class="world-image">
      <img src="assets/images/unknown-familiar/seen.jpg" alt="The Unknown Familiar — Seen" class="lb-trigger" data-src="assets/images/unknown-familiar/seen.jpg" data-alt="The Unknown Familiar — Seen" style="cursor:zoom-in;">
    </div>
  </article>

  <!-- 3: The Jibbletts — text left, image right -->
  <article class="world-entry">
    <div class="world-text">
      <p class="world-label">The Jibbletts &nbsp;·&nbsp; Look</p>
      <h2 class="world-title">The Jibbletts</h2>
      <p class="world-desc">Small, fluffy, and only for very, VERY patient people.</p>
      <a href="https://www.instagram.com/thepigletssatchel/" class="world-link" target="_blank" rel="noopener">Follow on Instagram →</a>
    </div>
    <div class="world-image">
      <img src="assets/images/jibbletts/outside-time.jpg" alt="The Jibbletts — Outside Time" class="lb-trigger" data-src="assets/images/jibbletts/outside-time.jpg" data-alt="The Jibbletts — Outside Time" style="cursor:zoom-in;">
    </div>
  </article>

  <!-- 4: The Soft Dark — image left, text right -->
  <article class="world-entry world-entry--flip">
    <div class="world-text">
      <p class="world-label">The Soft Dark &nbsp;·&nbsp; Look</p>
      <h2 class="world-title">The Soft Dark</h2>
      <p class="world-desc">Creature portraits from somewhere between the known and the not.</p>
      <a href="projects/softdark.html" class="world-link">Explore →</a>
    </div>
    <div class="world-image">
      <img src="assets/images/softdark-cast.webp" alt="The Soft Dark — creature cast" class="lb-trigger" data-src="assets/images/softdark-cast.webp" data-alt="The Soft Dark — creature cast" style="cursor:zoom-in;">
    </div>
  </article>

  <!-- 5: Tales from the Middle — text left, image right -->
  <article class="world-entry">
    <div class="world-text">
      <p class="world-label">Tales from the Middle &nbsp;·&nbsp; Look</p>
      <h2 class="world-title">Tales from the Middle</h2>
      <p class="world-desc">Things that matter, things that bother me, things I just wanted to make.</p>
      <a href="projects/tales.html" class="world-link">Explore →</a>
    </div>
    <div class="world-image">
      <img src="assets/images/neighborly-audit.webp" alt="Tales from the Middle" class="lb-trigger" data-src="assets/images/neighborly-audit.webp" data-alt="Tales from the Middle" style="cursor:zoom-in;">
    </div>
  </article>

</main>

<!-- ARCHIVE -->
<section class="archive-section">
  <hr class="archive-rule">
  <p class="archive-heading">Archive</p>
  <div class="archive-grid">
    <div class="archive-card">
      <img src="assets/images/ruby-cover.jpg" alt="Ruby &amp; the Garden Guardian">
      <span class="archive-badge">Sold Out</span>
      <p class="archive-card-name">Ruby &amp; the Garden Guardian</p>
    </div>
    <div class="archive-card">
      <img src="assets/images/seb-hero.jpg" alt="Second Edge Blades">
      <span class="archive-badge">On Hold</span>
      <p class="archive-card-name">Second Edge Blades</p>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer class="site-footer">
  <div class="footer-inner">
    <span class="footer-brand">The Piglet's Satchel</span>
    <!-- NOTE: The current site has no footer newsletter form. Update this action with the actual provider before shipping, or remove the form entirely. -->
    <form class="footer-newsletter" action="https://formsubmit.co/secondedgeblades@gmail.com" method="POST">
      <input type="email" name="email" placeholder="Email for studio updates" autocomplete="email">
      <button type="submit">Subscribe</button>
    </form>
    <div class="footer-socials">
      <a href="https://www.instagram.com/thepigletssatchel/" target="_blank" rel="noopener" aria-label="Instagram">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="5"/><circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none"/></svg>
      </a>
      <a href="https://www.youtube.com/channel/UCoem17n8G0htUS-azRIpjow" target="_blank" rel="noopener" aria-label="YouTube">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="5" width="20" height="14" rx="4"/><path d="M10 9l5 3-5 3V9z"/></svg>
      </a>
      <a href="https://www.etsy.com/shop/ThePigletsSatchel" target="_blank" rel="noopener" aria-label="Etsy">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M6 4h12M8 4v16M8 12h9M8 20h12"/></svg>
      </a>
    </div>
  </div>
  <div class="footer-bottom">
    <span>&copy; 2026 The Piglet's Satchel. All rights reserved.</span>
    <span><a href="terms.html">Terms</a> &middot; <a href="privacy.html">Privacy</a></span>
  </div>
</footer>

<!-- LIGHTBOX -->
<div id="lightbox" class="lb-overlay" role="dialog" aria-modal="true" aria-label="Image viewer" hidden>
  <button id="lb-close" class="lb-close" aria-label="Close image viewer">
    <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M18 6L6 18M6 6l12 12"/></svg>
  </button>
  <div class="lb-backdrop" id="lb-backdrop"></div>
  <div class="lb-content">
    <img id="lb-img" src="" alt="">
  </div>
</div>

<script>
  // Mobile menu
  const menuToggle = document.getElementById('menu-toggle');
  const mobileMenu = document.getElementById('mobile-menu');
  menuToggle.addEventListener('click', function () {
    const isHidden = mobileMenu.classList.toggle('hidden');
    menuToggle.setAttribute('aria-expanded', String(!isHidden));
  });

  // Lightbox
  const lb = document.getElementById('lightbox');
  const lbImg = document.getElementById('lb-img');
  const lbClose = document.getElementById('lb-close');
  const lbBackdrop = document.getElementById('lb-backdrop');

  function openLightbox(src, alt) {
    lbImg.src = src;
    lbImg.alt = alt || '';
    lb.hidden = false;
    document.body.style.overflow = 'hidden';
    lbClose.focus();
  }

  function closeLightbox() {
    lb.hidden = true;
    document.body.style.overflow = '';
    lbImg.src = '';
  }

  document.querySelectorAll('.lb-trigger').forEach(function(el) {
    el.addEventListener('click', function(e) {
      e.preventDefault();
      openLightbox(el.dataset.src || el.querySelector('img')?.src, el.dataset.alt || el.querySelector('img')?.alt);
    });
  });

  lbClose.addEventListener('click', closeLightbox);
  lbBackdrop.addEventListener('click', closeLightbox);
  document.addEventListener('keydown', function(e) {
    if (e.key === 'Escape' && !lb.hidden) closeLightbox();
  });
</script>

</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

Open `http://localhost:8000`. Confirm:
- White background, no paper texture
- Five world entries in alternating layout
- Each row is consistent height on desktop
- Images display fully (no cropping)
- Archive section below a thin rule
- Footer minimal with newsletter input and social icons
- Lightbox opens when clicking any world image

- [ ] **Step 3: Check console for errors**

Open DevTools → Console. Should be zero errors. If fonts don't load from Google Fonts, that is a local network issue — will work on the live site.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "design: rewrite homepage with worlds editorial layout"
```

---

## Task 3: Rewrite shop.html

**Files:**
- Replace: `shop.html`

The new shop.html is the home of the Battle Fairies checkout (moved from index.html), plus the existing catalog section. It includes the cart drawer, checkout modal, Stripe JS, cart.js, and shop.js — all previously on index.html. The nav on this page includes the cart toggle button.

- [ ] **Step 1: Replace shop.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Shop | The Piglet's Satchel</title>
  <meta name="description" content="Prints and objects from The Piglet's Satchel. Battle Fairies limited run prints on shimmer paper.">
  <link rel="icon" type="image/png" href="assets/images/logo-v3.png">
  <link rel="stylesheet" href="assets/css/style.css?v=4.0">
  <script src="https://js.stripe.com/v3/"></script>
</head>
<body>

<!-- NAV (includes cart toggle — this page only) -->
<header class="site-nav">
  <a href="index.html" class="site-brand">The Piglet's Satchel</a>
  <nav class="site-links" aria-label="Primary navigation">
    <a href="index.html#worlds">Worlds</a>
    <a href="shop.html">Shop</a>
    <a href="about.html">About</a>
  </nav>
  <div class="nav-right">
    <button id="cart-toggle" class="nav-cart-btn" aria-label="Open cart">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"><path d="M6 2L3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4H6zM3 6h18M16 10a4 4 0 0 1-8 0"/></svg>
      <span>Cart</span>
      <span id="cart-badge" class="nav-cart-badge" hidden>0</span>
    </button>
    <button class="nav-toggle" id="menu-toggle" aria-label="Toggle menu" aria-expanded="false">
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" aria-hidden="true">
        <path d="M4 7h16M4 12h16M4 17h16"/>
      </svg>
    </button>
  </div>
</header>

<nav id="mobile-menu" class="hidden" aria-label="Mobile navigation">
  <a href="index.html#worlds">Worlds</a>
  <a href="shop.html">Shop</a>
  <a href="about.html">About</a>
</nav>

<!-- SHOP HEADING -->
<div class="shop-page-heading">
  <h1>Shop</h1>
  <p>Limited run prints, hand-finished in-house. Once sold, not reprinted.</p>
</div>

<!-- BATTLE FAIRIES PRINTS -->
<div class="print-grid">

  <div class="print-card">
    <button class="print-card-image lb-trigger" data-src="assets/images/battle-fairies/bf-warrior-fairy.jpg" data-alt="Warrior Fairy — Battle Fairies print" aria-label="View Warrior Fairy full size">
      <img src="assets/images/battle-fairies/bf-warrior-fairy.jpg" alt="Warrior Fairy print">
      <span class="lb-zoom-hint">&#x26F6;</span>
    </button>
    <div class="print-card-body">
      <h3>Warrior Fairy</h3>
      <p class="print-size">8.5 × 11 in</p>
      <p class="print-price">$20 <span class="print-currency">CAD</span></p>
      <p class="print-shipping-info">$12 CA/US &middot; $32 Intl &middot; Free over $90</p>
      <div class="print-card-actions">
        <button class="concept-button dark add-to-cart-btn"
          data-price-id="price_1TqiM91Ks67NRN3TXvxL6ebN"
          data-name="Warrior Fairy"
          data-size="8.5 × 11 in"
          data-price="20"
          data-img="assets/images/battle-fairies/bf-warrior-fairy.jpg">Add to Cart</button>
        <button class="concept-button light buy-btn" data-price="price_1TqiM91Ks67NRN3TXvxL6ebN">Buy Now</button>
      </div>
    </div>
  </div>

  <div class="print-card">
    <button class="print-card-image lb-trigger" data-src="assets/images/battle-fairies/bf-hammer-time.jpg" data-alt="Hammer Time — Battle Fairies print" aria-label="View Hammer Time full size">
      <img src="assets/images/battle-fairies/bf-hammer-time.jpg" alt="Hammer Time print">
      <span class="lb-zoom-hint">&#x26F6;</span>
    </button>
    <div class="print-card-body">
      <h3>Hammer Time</h3>
      <p class="print-size">8.5 × 8.5 in</p>
      <p class="print-price">$20 <span class="print-currency">CAD</span></p>
      <p class="print-shipping-info">$12 CA/US &middot; $32 Intl &middot; Free over $90</p>
      <div class="print-card-actions">
        <button class="concept-button dark add-to-cart-btn"
          data-price-id="price_1TqiMA1Ks67NRN3T94t4WoMm"
          data-name="Hammer Time"
          data-size="8.5 × 8.5 in"
          data-price="20"
          data-img="assets/images/battle-fairies/bf-hammer-time.jpg">Add to Cart</button>
        <button class="concept-button light buy-btn" data-price="price_1TqiMA1Ks67NRN3T94t4WoMm">Buy Now</button>
      </div>
    </div>
  </div>

  <div class="print-card">
    <button class="print-card-image lb-trigger" data-src="assets/images/battle-fairies/bf-cat-lady.jpg" data-alt="Cat Lady — Battle Fairies print" aria-label="View Cat Lady full size">
      <img src="assets/images/battle-fairies/bf-cat-lady.jpg" alt="Cat Lady print">
      <span class="lb-zoom-hint">&#x26F6;</span>
    </button>
    <div class="print-card-body">
      <h3>Cat Lady</h3>
      <p class="print-size">8.5 × 8.5 in</p>
      <p class="print-price">$20 <span class="print-currency">CAD</span></p>
      <p class="print-shipping-info">$12 CA/US &middot; $32 Intl &middot; Free over $90</p>
      <div class="print-card-actions">
        <button class="concept-button dark add-to-cart-btn"
          data-price-id="price_1TqiMB1Ks67NRN3TAce77AtJ"
          data-name="Cat Lady"
          data-size="8.5 × 8.5 in"
          data-price="20"
          data-img="assets/images/battle-fairies/bf-cat-lady.jpg">Add to Cart</button>
        <button class="concept-button light buy-btn" data-price="price_1TqiMB1Ks67NRN3TAce77AtJ">Buy Now</button>
      </div>
    </div>
  </div>

  <div class="print-card">
    <button class="print-card-image lb-trigger" data-src="assets/images/battle-fairies/bf-samurai.jpg" data-alt="Samurai — Battle Fairies print" aria-label="View Samurai full size">
      <img src="assets/images/battle-fairies/bf-samurai.jpg" alt="Samurai print">
      <span class="lb-zoom-hint">&#x26F6;</span>
    </button>
    <div class="print-card-body">
      <h3>Samurai</h3>
      <p class="print-size">8.5 × 8.5 in</p>
      <p class="print-price">$20 <span class="print-currency">CAD</span></p>
      <p class="print-shipping-info">$12 CA/US &middot; $32 Intl &middot; Free over $90</p>
      <div class="print-card-actions">
        <button class="concept-button dark add-to-cart-btn"
          data-price-id="price_1TqiMC1Ks67NRN3T4EweoC45"
          data-name="Samurai"
          data-size="8.5 × 8.5 in"
          data-price="20"
          data-img="assets/images/battle-fairies/bf-samurai.jpg">Add to Cart</button>
        <button class="concept-button light buy-btn" data-price="price_1TqiMC1Ks67NRN3T4EweoC45">Buy Now</button>
      </div>
    </div>
  </div>

  <div class="print-card">
    <button class="print-card-image lb-trigger" data-src="assets/images/battle-fairies/bf-storm-rider.jpg" data-alt="Storm Rider — Battle Fairies print" aria-label="View Storm Rider full size">
      <img src="assets/images/battle-fairies/bf-storm-rider.jpg" alt="Storm Rider print">
      <span class="lb-zoom-hint">&#x26F6;</span>
    </button>
    <div class="print-card-body">
      <h3>Storm Rider</h3>
      <p class="print-size">8.5 × 8.5 in</p>
      <p class="print-price">$20 <span class="print-currency">CAD</span></p>
      <p class="print-shipping-info">$12 CA/US &middot; $32 Intl &middot; Free over $90</p>
      <div class="print-card-actions">
        <button class="concept-button dark add-to-cart-btn"
          data-price-id="price_1TqiMC1Ks67NRN3TvRUOc7G5"
          data-name="Storm Rider"
          data-size="8.5 × 8.5 in"
          data-price="20"
          data-img="assets/images/battle-fairies/bf-storm-rider.jpg">Add to Cart</button>
        <button class="concept-button light buy-btn" data-price="price_1TqiMC1Ks67NRN3TvRUOc7G5">Buy Now</button>
      </div>
    </div>
  </div>

  <div class="print-card">
    <button class="print-card-image lb-trigger" data-src="assets/images/battle-fairies/bf-battle-dragon.jpg" data-alt="Battle Dragon — Battle Fairies print" aria-label="View Battle Dragon full size">
      <img src="assets/images/battle-fairies/bf-battle-dragon.jpg" alt="Battle Dragon print">
      <span class="lb-zoom-hint">&#x26F6;</span>
    </button>
    <div class="print-card-body">
      <h3>Battle Dragon</h3>
      <p class="print-size">8.5 × 8.5 in</p>
      <p class="print-price">$20 <span class="print-currency">CAD</span></p>
      <p class="print-shipping-info">$12 CA/US &middot; $32 Intl &middot; Free over $90</p>
      <div class="print-card-actions">
        <button class="concept-button dark add-to-cart-btn"
          data-price-id="price_1TqiMD1Ks67NRN3TPyj4REw8"
          data-name="Battle Dragon"
          data-size="8.5 × 8.5 in"
          data-price="20"
          data-img="assets/images/battle-fairies/bf-battle-dragon.jpg">Add to Cart</button>
        <button class="concept-button light buy-btn" data-price="price_1TqiMD1Ks67NRN3TPyj4REw8">Buy Now</button>
      </div>
    </div>
  </div>

</div>

<!-- BUNDLE -->
<div class="bundle-card">
  <div class="bundle-card-copy">
    <p class="panel-kicker">Full Collection</p>
    <h3>The Complete Set — All 6 Prints</h3>
    <p>One of every fairy. Collect the whole squad.</p>
  </div>
  <div class="bundle-card-action">
    <p class="bundle-price">$100 <span class="print-currency">CAD</span> <span class="bundle-savings">Get 1 free</span></p>
    <button class="concept-button dark buy-btn" data-price="price_1TqiMD1Ks67NRN3To7BuQ8J8">Buy the Set</button>
  </div>
</div>

<p class="shipping-note">Shipping: $12 CAD within Canada &amp; USA &middot; $32 CAD international &middot; Free on orders over $90 CAD</p>

<!-- CATALOG (JS-rendered) -->
<div class="shop-catalog-section">
  <h2>All products</h2>
  <div class="shop-filter-row" data-shop-filters="#shop-catalog-grid"></div>
  <div id="shop-catalog-grid" class="shop-grid-full" data-shop-preview data-project="all" data-limit="200"></div>
</div>

<!-- FOOTER -->
<footer class="site-footer">
  <div class="footer-inner">
    <span class="footer-brand">The Piglet's Satchel</span>
    <!-- NOTE: The current site has no footer newsletter form. Update this action with the actual provider before shipping, or remove the form entirely. -->
    <form class="footer-newsletter" action="https://formsubmit.co/secondedgeblades@gmail.com" method="POST">
      <input type="email" name="email" placeholder="Email for studio updates" autocomplete="email">
      <button type="submit">Subscribe</button>
    </form>
    <div class="footer-socials">
      <a href="https://www.instagram.com/thepigletssatchel/" target="_blank" rel="noopener" aria-label="Instagram">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="5"/><circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none"/></svg>
      </a>
      <a href="https://www.youtube.com/channel/UCoem17n8G0htUS-azRIpjow" target="_blank" rel="noopener" aria-label="YouTube">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="5" width="20" height="14" rx="4"/><path d="M10 9l5 3-5 3V9z"/></svg>
      </a>
      <a href="https://www.etsy.com/shop/ThePigletsSatchel" target="_blank" rel="noopener" aria-label="Etsy">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M6 4h12M8 4v16M8 12h9M8 20h12"/></svg>
      </a>
    </div>
  </div>
  <div class="footer-bottom">
    <span>&copy; 2026 The Piglet's Satchel. All rights reserved.</span>
    <span><a href="terms.html">Terms</a> &middot; <a href="privacy.html">Privacy</a></span>
  </div>
</footer>

<!-- CART BACKDROP -->
<div id="cart-backdrop" class="cart-backdrop" hidden></div>

<!-- CART DRAWER -->
<div id="cart-drawer" class="cart-drawer" role="dialog" aria-label="Shopping cart" aria-modal="true">
  <div class="cart-drawer-header">
    <h2 class="cart-drawer-title">Your Cart</h2>
    <button id="cart-close" class="cart-close-btn lb-close" aria-label="Close cart">
      <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M18 6L6 18M6 6l12 12"/></svg>
    </button>
  </div>
  <div id="cart-empty" class="cart-empty">
    <p>Your cart is empty.</p>
    <a href="#" id="cart-browse-link" class="inline-link" onclick="closeCart()">Browse prints &rarr;</a>
  </div>
  <div id="cart-item-list" class="cart-item-list"></div>
  <div id="cart-footer" class="cart-footer" hidden>
    <div class="shipping-progress-wrap">
      <div class="shipping-progress-track">
        <div id="shipping-progress-bar" class="shipping-progress-bar" style="width:0%"></div>
      </div>
      <p id="shipping-progress-label" class="shipping-progress-label">Add $90 more for free shipping</p>
    </div>
    <div class="cart-subtotal-row">
      <span>Subtotal</span>
      <span id="cart-subtotal">$0 CAD</span>
    </div>
    <p class="cart-shipping-note">Shipping calculated at checkout based on your address</p>
    <button id="cart-checkout-btn" class="concept-button dark cart-checkout-btn">Checkout</button>
    <p id="cart-error" class="cart-error" hidden></p>
  </div>
</div>

<!-- CHECKOUT MODAL -->
<div id="checkout-modal" class="co-overlay" hidden>
  <div class="co-backdrop" id="co-backdrop"></div>
  <div class="co-panel">
    <button id="co-close" class="co-close lb-close" aria-label="Close checkout">
      <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M18 6L6 18M6 6l12 12"/></svg>
    </button>
    <div id="co-loading" class="co-loading">
      <div class="co-spinner"></div>
      <p>Loading secure checkout&hellip;</p>
    </div>
    <div id="checkout"></div>
  </div>
</div>

<!-- LIGHTBOX -->
<div id="lightbox" class="lb-overlay" role="dialog" aria-modal="true" aria-label="Image viewer" hidden>
  <button id="lb-close" class="lb-close" aria-label="Close image viewer">
    <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M18 6L6 18M6 6l12 12"/></svg>
  </button>
  <div class="lb-backdrop" id="lb-backdrop"></div>
  <div class="lb-content">
    <img id="lb-img" src="" alt="">
  </div>
</div>

<script>
  // Mobile menu
  const menuToggle = document.getElementById('menu-toggle');
  const mobileMenu = document.getElementById('mobile-menu');
  menuToggle.addEventListener('click', function () {
    const isHidden = mobileMenu.classList.toggle('hidden');
    menuToggle.setAttribute('aria-expanded', String(!isHidden));
  });

  // Stripe + embedded checkout
  const STRIPE_PK = 'pk_live_51Syk8A1Ks67NRN3TO6gdeUt2fTG1bnMpJZxhfw8SgB3HBhNrcmnIsddCngJO8Eo366BW2sFuYceh7tJ8y6QlKDrR00jZNMU6su';
  window.STRIPE_PK = STRIPE_PK;
  const stripe = Stripe(STRIPE_PK);
  let checkoutInstance = null;

  const coModal    = document.getElementById('checkout-modal');
  const coClose    = document.getElementById('co-close');
  const coBackdrop = document.getElementById('co-backdrop');
  const coLoading  = document.getElementById('co-loading');
  const coContainer = document.getElementById('checkout');

  function clearEl(el) { while (el.firstChild) el.removeChild(el.firstChild); }

  function resetLoader() {
    clearEl(coLoading);
    const spin = document.createElement('div');
    spin.className = 'co-spinner';
    const txt = document.createElement('p');
    txt.textContent = 'Loading secure checkout…';
    coLoading.appendChild(spin);
    coLoading.appendChild(txt);
  }

  async function openCheckout(priceId) {
    coModal.hidden = false;
    coLoading.hidden = false;
    clearEl(coContainer);
    document.body.style.overflow = 'hidden';
    try {
      const res = await fetch('/api/checkout', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ priceId }),
      });
      const data = await res.json();
      if (data.error) throw new Error(data.error);
      coLoading.hidden = true;
      checkoutInstance = await stripe.initEmbeddedCheckout({ clientSecret: data.clientSecret });
      checkoutInstance.mount('#checkout');
    } catch (err) {
      clearEl(coLoading);
      const msg = document.createElement('p');
      msg.textContent = 'Something went wrong. Please try again.';
      msg.style.cssText = 'color:#c0392b;padding:2rem;text-align:center;';
      coLoading.appendChild(msg);
      console.error(err);
    }
  }

  function closeCheckout() {
    coModal.hidden = true;
    document.body.style.overflow = '';
    if (checkoutInstance) { checkoutInstance.destroy(); checkoutInstance = null; }
    clearEl(coContainer);
    coLoading.hidden = false;
    resetLoader();
  }

  document.querySelectorAll('.buy-btn').forEach(function(btn) {
    btn.addEventListener('click', function() { openCheckout(btn.dataset.price); });
  });

  coClose.addEventListener('click', closeCheckout);
  coBackdrop.addEventListener('click', closeCheckout);
  document.addEventListener('keydown', function(e) {
    if (e.key === 'Escape' && !coModal.hidden) closeCheckout();
  });

  // Lightbox
  const lb = document.getElementById('lightbox');
  const lbImg = document.getElementById('lb-img');
  const lbClose = document.getElementById('lb-close');
  const lbBackdrop = document.getElementById('lb-backdrop');

  function openLightbox(src, alt) {
    lbImg.src = src;
    lbImg.alt = alt || '';
    lb.hidden = false;
    document.body.style.overflow = 'hidden';
    lbClose.focus();
  }
  function closeLightbox() {
    lb.hidden = true;
    document.body.style.overflow = '';
    lbImg.src = '';
  }
  document.querySelectorAll('.lb-trigger').forEach(function(el) {
    el.addEventListener('click', function(e) {
      e.preventDefault();
      openLightbox(el.dataset.src, el.dataset.alt);
    });
  });
  lbClose.addEventListener('click', closeLightbox);
  lbBackdrop.addEventListener('click', closeLightbox);
  document.addEventListener('keydown', function(e) {
    if (e.key === 'Escape' && !lb.hidden) closeLightbox();
  });
</script>
<script src="assets/js/cart.js?v=2"></script>
<script src="assets/js/shop.js?v=2"></script>
<script src="assets/js/shop-products.js"></script>
<script src="assets/js/shop-render.js"></script>

</body>
</html>
```

- [ ] **Step 2: Verify in browser**

Open `http://localhost:8000/shop.html`. Confirm:
- White background, new nav with Cart button on the right
- Three Battle Fairies print cards in a grid
- Cart icon shows badge when "Add to Cart" is clicked (requires cart.js to initialize)
- Lightbox opens on print image click
- "Buy Now" triggers the Stripe modal (will show a network error locally — that's correct, the `/api/checkout` endpoint only works on the live site)

- [ ] **Step 3: Commit**

```bash
git add shop.html
git commit -m "design: rewrite shop page, move Battle Fairies checkout from homepage"
```

---

## Task 4: Rewrite about.html

**Files:**
- Replace: `about.html`

- [ ] **Step 1: Replace about.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>About — The Piglet's Satchel</title>
  <meta name="description" content="CK Armstrong is a musician, writer, and visual artist. The Piglet's Satchel is where the work stays whole.">
  <meta property="og:title" content="About | The Piglet's Satchel">
  <meta property="og:description" content="CK Armstrong is a musician, writer, and visual artist making strange work carefully.">
  <meta property="og:image" content="https://thepigletssatchel.ca/assets/images/logo-v3.png">
  <meta property="og:url" content="https://thepigletssatchel.ca/about.html">
  <meta name="twitter:card" content="summary">
  <link rel="icon" type="image/png" href="assets/images/logo-v3.png">
  <link rel="stylesheet" href="assets/css/style.css?v=4.0">
</head>
<body>

<header class="site-nav">
  <a href="index.html" class="site-brand">The Piglet's Satchel</a>
  <nav class="site-links" aria-label="Primary navigation">
    <a href="index.html#worlds">Worlds</a>
    <a href="shop.html">Shop</a>
    <a href="about.html">About</a>
  </nav>
  <button class="nav-toggle" id="menu-toggle" aria-label="Toggle menu" aria-expanded="false">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" aria-hidden="true">
      <path d="M4 7h16M4 12h16M4 17h16"/>
    </svg>
  </button>
</header>

<nav id="mobile-menu" class="hidden" aria-label="Mobile navigation">
  <a href="index.html#worlds">Worlds</a>
  <a href="shop.html">Shop</a>
  <a href="about.html">About</a>
</nav>

<main class="about-page">
  <h1>About</h1>

  <p>The Piglet's Satchel is where I put everything I make, regardless of what I think about it. It's a record of progress, or lack of it, depending on the week. It keeps the wolves from the door. I have to be obsessed with something healthy, and this is what I landed on. The alternative doesn't bear thinking about.</p>
  <p>— CK Armstrong</p>

  <div class="about-links">
    <a href="https://www.instagram.com/thepigletssatchel/" target="_blank" rel="noopener">Instagram</a>
    <a href="https://www.youtube.com/channel/UCoem17n8G0htUS-azRIpjow" target="_blank" rel="noopener">YouTube</a>
    <a href="https://www.etsy.com/shop/ThePigletsSatchel" target="_blank" rel="noopener">Etsy</a>
  </div>
</main>

<footer class="site-footer">
  <div class="footer-inner">
    <span class="footer-brand">The Piglet's Satchel</span>
    <!-- NOTE: The current site has no footer newsletter form. Update this action with the actual provider before shipping, or remove the form entirely. -->
    <form class="footer-newsletter" action="https://formsubmit.co/secondedgeblades@gmail.com" method="POST">
      <input type="email" name="email" placeholder="Email for studio updates" autocomplete="email">
      <button type="submit">Subscribe</button>
    </form>
    <div class="footer-socials">
      <a href="https://www.instagram.com/thepigletssatchel/" target="_blank" rel="noopener" aria-label="Instagram">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="5"/><circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none"/></svg>
      </a>
      <a href="https://www.youtube.com/channel/UCoem17n8G0htUS-azRIpjow" target="_blank" rel="noopener" aria-label="YouTube">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="5" width="20" height="14" rx="4"/><path d="M10 9l5 3-5 3V9z"/></svg>
      </a>
      <a href="https://www.etsy.com/shop/ThePigletsSatchel" target="_blank" rel="noopener" aria-label="Etsy">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M6 4h12M8 4v16M8 12h9M8 20h12"/></svg>
      </a>
    </div>
  </div>
  <div class="footer-bottom">
    <span>&copy; 2026 The Piglet's Satchel. All rights reserved.</span>
    <span><a href="terms.html">Terms</a> &middot; <a href="privacy.html">Privacy</a></span>
  </div>
</footer>

<script>
  const menuToggle = document.getElementById('menu-toggle');
  const mobileMenu = document.getElementById('mobile-menu');
  menuToggle.addEventListener('click', function () {
    const isHidden = mobileMenu.classList.toggle('hidden');
    menuToggle.setAttribute('aria-expanded', String(!isHidden));
  });
</script>

</body>
</html>
```

- [ ] **Step 2: Verify**

Open `http://localhost:8000/about.html`. Single column, max-width centered, existing copy intact, platform links at the bottom below a rule.

- [ ] **Step 3: Commit**

```bash
git add about.html
git commit -m "design: rewrite about page with minimal single-column layout"
```

---

## Task 5: Reskin project pages

**Files:**
- Modify: `projects/softdark.html`
- Modify: `projects/tales.html`
- Modify: `projects/hoptwice.html`
- Modify: `projects/ruby.html`
- Modify: `projects/seb.html`

Each project page needs: (1) `style.css` link updated to `v=4.0`, (2) Tailwind link removed, (3) nav/footer replaced with the new markup. The existing page content (images, descriptions, grids) is preserved as-is.

The nav/footer HTML block is the same for all project pages, with paths adjusted for the `projects/` subdirectory.

- [ ] **Step 1: Read each project page to identify existing nav/footer boundaries**

For each file in `projects/`, locate the opening `<header` tag and the closing `</footer>` tag. Everything between those markers is the page content — preserve it exactly.

- [ ] **Step 2: Replace the nav, footer, and stylesheet links in projects/softdark.html**

In the `<head>`:
- Remove: `<link rel="stylesheet" href="../assets/css/tailwind.css">`
- Replace: `<link rel="stylesheet" href="../assets/css/style.css">` → `<link rel="stylesheet" href="../assets/css/style.css?v=4.0">`

Replace the entire `<header>` block (from `<header` to its closing `</header>`) with:

```html
<header class="site-nav">
  <a href="../index.html" class="site-brand">The Piglet's Satchel</a>
  <nav class="site-links" aria-label="Primary navigation">
    <a href="../index.html#worlds">Worlds</a>
    <a href="../shop.html">Shop</a>
    <a href="../about.html">About</a>
  </nav>
  <button class="nav-toggle" id="menu-toggle" aria-label="Toggle menu" aria-expanded="false">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" aria-hidden="true">
      <path d="M4 7h16M4 12h16M4 17h16"/>
    </svg>
  </button>
</header>

<nav id="mobile-menu" class="hidden" aria-label="Mobile navigation">
  <a href="../index.html#worlds">Worlds</a>
  <a href="../shop.html">Shop</a>
  <a href="../about.html">About</a>
</nav>
```

Replace the entire `<footer>` block with:

```html
<footer class="site-footer">
  <div class="footer-inner">
    <span class="footer-brand">The Piglet's Satchel</span>
    <!-- NOTE: The current site has no footer newsletter form. Update this action with the actual provider before shipping, or remove the form entirely. -->
    <form class="footer-newsletter" action="https://formsubmit.co/secondedgeblades@gmail.com" method="POST">
      <input type="email" name="email" placeholder="Email for studio updates" autocomplete="email">
      <button type="submit">Subscribe</button>
    </form>
    <div class="footer-socials">
      <a href="https://www.instagram.com/thepigletssatchel/" target="_blank" rel="noopener" aria-label="Instagram">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="5"/><circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none"/></svg>
      </a>
      <a href="https://www.youtube.com/channel/UCoem17n8G0htUS-azRIpjow" target="_blank" rel="noopener" aria-label="YouTube">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="5" width="20" height="14" rx="4"/><path d="M10 9l5 3-5 3V9z"/></svg>
      </a>
      <a href="https://www.etsy.com/shop/ThePigletsSatchel" target="_blank" rel="noopener" aria-label="Etsy">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M6 4h12M8 4v16M8 12h9M8 20h12"/></svg>
      </a>
    </div>
  </div>
  <div class="footer-bottom">
    <span>&copy; 2026 The Piglet's Satchel. All rights reserved.</span>
    <span><a href="../terms.html">Terms</a> &middot; <a href="../privacy.html">Privacy</a></span>
  </div>
</footer>
```

Add or replace the mobile menu script at the bottom of `<body>` (before `</body>`):

```html
<script>
  const menuToggle = document.getElementById('menu-toggle');
  const mobileMenu = document.getElementById('mobile-menu');
  menuToggle.addEventListener('click', function () {
    const isHidden = mobileMenu.classList.toggle('hidden');
    menuToggle.setAttribute('aria-expanded', String(!isHidden));
  });
</script>
```

- [ ] **Step 3: Repeat for the remaining four project pages**

Apply the identical changes to `projects/tales.html`, `projects/hoptwice.html`, `projects/ruby.html`, and `projects/seb.html`. The only difference is `../` prefix on paths — same as above for all five files.

- [ ] **Step 4: Verify each project page in browser**

Open each in turn:
- `http://localhost:8000/projects/softdark.html`
- `http://localhost:8000/projects/tales.html`
- `http://localhost:8000/projects/hoptwice.html`
- `http://localhost:8000/projects/ruby.html`
- `http://localhost:8000/projects/seb.html`

Each should show the new nav, the existing page content (images and text unchanged), and the new footer. No paper texture, white background.

- [ ] **Step 5: Commit**

```bash
git add projects/softdark.html projects/tales.html projects/hoptwice.html projects/ruby.html projects/seb.html
git commit -m "design: apply new nav/footer to all project pages"
```

---

## Task 6: Mobile verification pass

**Files:** No changes — this task identifies issues to fix.

Resize the browser to 375px wide (iPhone viewport) and check each page. Expected behaviour per the spec:

- [ ] **Step 1: Check index.html at 375px**

The `.site-links` desktop nav should be hidden, hamburger visible. Each world entry should stack: image on top, text below. No horizontal overflow. Archive grid should be two columns.

If the world-entry stack order is wrong (text appearing above image), add the `.world-image { order: 1 }` / `.world-text { order: 2 }` rules to the mobile breakpoint in style.css. These are already in the CSS written in Task 1 — verify they're active.

- [ ] **Step 2: Check shop.html at 375px**

Print grid should be single column. Cart button in nav should remain visible.

- [ ] **Step 3: Check about.html at 375px**

Single column, padding reduced to 20px sides.

- [ ] **Step 4: Fix any issues found**

Edit `assets/css/style.css` for each issue. Common issues to watch:
- Text overflowing its column
- Images wider than the viewport
- Footer newsletter input too wide for mobile

- [ ] **Step 5: Commit if changes were needed**

```bash
git add assets/css/style.css
git commit -m "design: fix mobile layout issues"
```

If no issues were found, skip this commit.

---

## Task 7: Commit and deploy

- [ ] **Step 1: Final check across all pages**

Open each page at desktop width in `http://localhost:8000`. Confirm:
- No console errors on any page
- Consistent nav and footer across all pages
- No `tailwind.css` link in any `<head>`
- Cart works on shop.html (badge increments on "Add to Cart")
- Lightbox works on index.html and shop.html

- [ ] **Step 2: Push to main**

```bash
git status
git push origin main
```

Cloudflare Pages will auto-deploy from the `main` branch push. Deployment typically completes in 1–2 minutes.

- [ ] **Step 3: Verify on live site**

Open `https://thepigletssatchel.ca` and confirm:
- Fonts load (Newsreader + DM Sans from Google Fonts)
- White background, no paper texture
- World entries display correctly
- Navigate to shop.html — confirm prints grid and Cart button visible
- Add an item to cart — confirm drawer opens and badge appears
- Navigate to about.html and each project page — confirm nav and footer are consistent
