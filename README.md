# Mandi & Co.

**The everyday store, priced plainly.**

An original ecommerce homepage built as a single self-contained HTML file — no build step, no framework, no external product images. Open `index.html` and it runs.

**Live:** https://ershaurya0227.github.io/mandi-and-co/

![Mandi & Co. homepage](docs/screenshots/preview-desktop.png)

## What's inside

- **Header with live search** — filters the shelf as you type (`/` focuses search, empty state with reset)
- **Hero banner** with an original market-stall line drawing, drawn in SVG code
- **Category shelves** — Groceries, Home & Kitchen, Electronics, Personal Care; filter from the nav, the shelf ledger, or the footer
- **Product listing** — 16 products with original SVG specimen-plate illustrations, shelf-tag pricing (selling price first, MRP struck through), ratings and discount tags
- **Working cart** — count badge, slide-in drawer, quantity +/−, remove, subtotal / MRP savings / delivery totals, free-delivery progress bar (free above ₹499), checkout that clears the cart
- **Sort** by price, rating or discount
- **Wishlist** toggle with count, **quick-view modal** with specs and add-to-cart, **toast** notifications
- **Persistence** — cart and wishlist survive reloads via `localStorage`
- **Keyboard access** — Esc closes drawer/modal, focus-visible outlines, ARIA labels
- **Mobile responsive** — verified at 390px with no horizontal overflow

![Product shelf](docs/screenshots/preview-shop.png)

![Cart drawer](docs/screenshots/preview-cart.png)

## Design

Two references, deliberately paired:

- **JioMart's discovery redesign** — price-first shelf-tag cards, category clarity, ratings on the card.
- **Aesop** — cream paper canvas (`#FAF7F0`), graphite ink, square corners, hairline borders instead of shadows, one serif moment (Fraunces) against a grotesque (Inter) with mono labels (IBM Plex Mono).

The owned motif is the **shelf-tag ledger**: numbered shelves ("Shelf 01"), numbered specimen plates ("No. 01"), a strict hairline grid, no gradients and no rounded SaaS cards. One muted clay accent.

Product visuals are 16 original SVG illustrations drawn in code, so nothing external can break. The only external dependency is Google Fonts, with system fallbacks.

![Mobile](docs/screenshots/preview-mobile.png)

## Testing

Automated headless-Chromium suite: **35 assertions × 10 rounds = 350/350 pass** — rendering, search, empty state, category filter, sorting both ways, cart add/count/persistence, drawer totals, free-shipping logic, quantity +/−, remove, wishlist, quick view, modal add-to-cart, Esc handling, checkout, visuals, and no horizontal overflow on desktop or mobile.

## Run it

```bash
# any static server, or just open the file
python3 -m http.server 8000
# then visit http://localhost:8000
```

Built by [Shaurya Srivastava](https://github.com/ershaurya0227) — B.Tech CSE 2027, University of Lucknow.
