# 🍗 Crunchy Clucks — Restaurant Website

A high-energy, single-page restaurant website for **Crunchy Clucks**, a premium fried chicken brand. Built with a bold brutalist design system featuring parallax scrolling, animated tickers, and a fully structured menu and order flow.

---

## Live Preview

> Open `index.html` in any browser — no build step required.

---

## Pages / Sections

| Section | Description |
|---|---|
| **Home** | Hero with parallax background and mouse-tilt text, CTA button |
| **Our Story** | Brand backstory with parallax kitchen image |
| **Favorite Flavors** | Bento grid of featured menu items |
| **Full Menu** | Category-filtered grid (Buckets, Sandwiches, Sides, Drinks) |
| **Order Online** | Sidebar navigation + product grid + live cart summary |
| **Contact** | Parallax hero, contact form, hours, location cards, and map |
| **Footer** | Links, hours, social icons, and developer credit |

---

## Features

- **Parallax scrolling** on hero, Our Story, and Contact sections
- **Mouse-tilt 3D effect** on the hero headline (CSS perspective transform)
- **Animated marquee ticker** — delivery & brand info banner
- **Category filter chips** — filter menu items without page reload
- **Add-to-cart feedback** — button flashes a ✓ on click
- **Scroll reveal animations** — sections fade and slide into view
- **Active nav highlight** — tracks current section on scroll
- **Sticky Order Now** side button — always visible on the right edge
- **Fully responsive** — collapses gracefully on mobile

---

## Tech Stack

| Tool | Usage |
|---|---|
| HTML5 | Structure |
| CSS3 | Layouts, animations, parallax, brutalist shadows |
| Tailwind CSS (CDN) | Utility classes and custom theme tokens |
| Google Fonts — **Anton** | Display / headline typeface |
| Google Fonts — **DM Sans** | Body / UI typeface |
| Material Symbols | Icons throughout the UI |
| Vanilla JavaScript | Parallax, scroll reveal, category filter, tilt effect |

---

## Design System

- **Primary Red** `#D82D01` — CTAs, badges, prices, active states
- **Sun Yellow** `#F8E69E` — main page background
- **Ink Black** `#1B1B1B` — borders, typography, hard shadows
- **Brutalist shadows** — 4–8px hard offset, no blur
- **Sharp corners** — 0px border-radius on all structural elements
- **Pill chips** — only dietary/filter labels use rounded shapes

---

## Pricing

All prices are in **Indian Rupees (₹)**, converted at ₹84 / USD.

---

## Project Structure

```
crunchy-clucks/
├── index.html                          # Main single-page website
├── home_crunchy_clucks/
│   ├── code.html                       # Original home page design
│   └── screen.png                      # Design reference screenshot
├── menu_crunchy_clucks/
│   ├── code.html
│   └── screen.png
├── order_online_crunchy_clucks/
│   ├── code.html
│   └── screen.png
├── contact_crunchy_clucks/
│   ├── code.html
│   └── screen.png
├── crunchy_clucks_restaurant_app_1/
│   └── code.html
├── crunchy_clucks_restaurant_app_2/
│   └── code.html
└── the_design_system/
    └── DESIGN.md                       # Full design tokens and guidelines
```

---

## Getting Started

```bash
# Clone the repo
git clone https://github.com/Kishore37sk/crunchy-clucks.git

# Open in browser
open index.html
```

No dependencies to install. Everything loads from CDN.

---

## Developer

Built by **[Kishore Kumar](https://kishore37sk.github.io/personal_website/)**
