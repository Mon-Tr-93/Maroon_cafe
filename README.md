# Maroon Café ☕

**Live site:** https://mon-tr-93.github.io/Maroon_cafe/

An Arabic (RTL) menu-and-ordering website for **Maroon Café**, an online coffee shop in southern Iraq. Customers browse the menu, pick quantities, and send their order straight to the café on WhatsApp — no app, no account.

![Maroon Café preview](docs/preview.jpg)

## Features
- **Full drinks menu** with categories (iced coffee, light / sugar-free coffee, signature drinks) and prices in Iraqi dinar.
- **Order via WhatsApp** — choose quantities with + / − and the site builds a ready-to-send WhatsApp message with the whole order.
- **Arabic-first, right-to-left design** with custom Arabic and Latin fonts bundled locally.
- **Fast repeat visits** — a service worker (`sw.js`) caches the site so it loads fast on repeat visits.
- **Mobile-first layout** made for phones, where most orders come from.
- Sections for **About us**, what comes with each order, the loyalty offer (5th cup free), and contact links (WhatsApp, Instagram).

## Tech
Plain **HTML, CSS and JavaScript** — no framework, no build step.

| File | Purpose |
|---|---|
| `index.html` | Page structure and inline SVG icons |
| `styles.css` | Styling and the maroon/gold theme |
| `menu.js` | Menu data (items, descriptions, prices) |
| `app.js` | Menu rendering, quantity picker, WhatsApp order message |
| `sw.js` | Service worker for offline caching |
| `fonts/`, `images/` | Local fonts and images |

## Run locally
Open `index.html` in a browser, or serve the folder with any static server:

```bash
npx serve .
```

## Updating the site
After changing any file, bump the `?v=` number on `styles.css` in `index.html` **and** the `VERSION` constant in `sw.js`, so visitors get the new version instead of the cached one.

Hosted on **GitHub Pages** from the `main` branch.
