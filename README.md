# ☕ Andean Roast — South American Coffee Shop

> *"The Art of the Bean"* — A premium static website for a South American single-origin coffee brand.

![Andean Roast](screen.png)

---

## 📖 Overview

**Andean Roast** is a beautifully crafted, multi-page static website for a specialty coffee brand that sources premium single-origin beans directly from small-lot farmers across South America and Ethiopia. The site bridges the gap between sustainable Andean farms and coffee lovers, celebrating the rich heritage of South American coffee culture.

Founded in 2024, the brand was inspired by a backpacking trip through the Colombian Andes — a journey that revealed extraordinary micro-lot coffees that rarely make it beyond their region of origin.

---

## 🌐 Pages

| Page | File | Description |
|------|------|-------------|
| **Home** | `index.html` | Hero landing page with featured blends and newsletter signup |
| **Shop** | `shop.html` | Product catalog with filtering, sorting, and flavor profiles |
| **Origins** | `origins.html` | Stories behind each coffee-growing region |
| **Brewing** | `brewing.html` | Expert brewing guides (Pour Over, French Press) |
| **Our Story** | `our-story.html` | Brand history and contact information |

---

## ✨ Features

- **Responsive Design** — Fully mobile-friendly layout using Tailwind CSS
- **Sticky Navigation** — Frosted-glass header with active page highlighting
- **Product Catalog** — Filter by origin (Colombia, Brazil, Ethiopia, Peru) and sort by popularity or strength
- **Flavor Profiles** — Visual intensity meters and taste-tag chips for each blend
- **Brewing Guides** — Step-by-step instructions for Pour Over (V60) and French Press methods
- **Newsletter Signup** — "Roast Masters Club" subscription with 15% off first order
- **Origin Stories** — Deep-dives into each coffee-growing region and farming partnerships
- **Contact** — Direct email link at `hello@andeanroast.com`

---

## 🛍️ Featured Products

| Product | Origin | Tasting Notes | Intensity | Price |
|---------|--------|---------------|-----------|-------|
| **Huila Reserve** | Colombia, Huila Region | Nutty, Fruity | ⭐⭐⭐ (3/5) | $24.00 |
| **Santos Gold** | Brazil, Cerrado Mineiro | Chocolate, Caramel | ⭐⭐⭐⭐ (4/5) | $22.50 |
| **Yirgacheffe Bloom** | Ethiopia, Yirgacheffe | Floral, Citrus | ⭐⭐ (2/5) | $28.00 |

---

## 🗺️ Coffee Origins

- 🇨🇴 **Colombia** — High-altitude volcanic soil of the Andes; bright acidity and fruity Arabica notes
- 🇧🇷 **Brazil** — Cerrado Mineiro region; velvety dark roasts with chocolate and caramel
- 🇵🇪 **Peru** — Andean micro-lots with sustainable farming partnerships
- 🇪🇹 **Ethiopia** *(Special Selection)* — Yirgacheffe; complex floral aromas and tea-like body

---

## ☕ Brewing Guides

### Pour Over (V60)
| Parameter | Value |
|-----------|-------|
| Ratio | 1:16 (20g coffee : 320ml water) |
| Grind | Medium-Fine |
| Temperature | 93°C / 200°F |
| Brew Time | 2:30 – 3:00 min |

### French Press
| Parameter | Value |
|-----------|-------|
| Ratio | 1:15 (30g coffee : 450ml water) |
| Grind | Coarse |
| Temperature | 95°C / 203°F |
| Brew Time | 4:00 min |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **HTML5** | Page structure and semantic markup |
| **Tailwind CSS** (CDN) | Utility-first styling and responsive layout |
| **Google Fonts** — Work Sans | Primary display and body typeface |
| **Google Material Symbols** | Icon set throughout the UI |

### Design Tokens
```
Primary Color:        #d47311  (Andean Orange)
Background Light:     #faf7f2  (Warm Cream)
Background Dark:      #f2ece4  (Warm Linen)
Font Family:          Work Sans (300–900 weight)
```

---

## 📁 Project Structure

```
stitch_home_south_american_coffee_shop/
├── index.html        # Home page — hero, featured blends, newsletter
├── shop.html         # Product catalog with filters and flavor cards
├── origins.html      # Coffee origin stories and farm partnerships
├── brewing.html      # Brewing method guides
├── our-story.html    # Brand story and contact
├── screen.png        # Project screenshot / preview image
└── README.md         # This file
```

---

## 🚀 Getting Started

No build tools or dependencies required. Simply open any HTML file in your browser:

```bash
# Open the home page directly
start stitch_home_south_american_coffee_shop/index.html
```

Or serve it locally with any static file server:

```bash
# Using Python
python -m http.server 8080 --directory stitch_home_south_american_coffee_shop

# Using Node.js (npx)
npx serve stitch_home_south_american_coffee_shop
```

Then visit `http://localhost:8080` in your browser.

---

## 📍 Contact & Location

- **Email:** hello@andeanroast.com
- **Address:** 123 Arabica Way, Roast District, NY 10012

---

## 📄 License

© 2024 Andean Roast Coffee. All rights reserved.
