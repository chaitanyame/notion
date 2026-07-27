# WikiBase

> Connected Team Knowledge Management — Landing Page

**WikiBase** combines the flexibility of a wiki with the structure of a database. This repository contains the marketing landing page, built from a DESIGN.md token specification using semantic CSS custom properties.

## 📚 Features

- **Linked Documents** — Bi-directional linking between pages with automatic backlink tracking
- **Database Views** — Tables, boards, calendars, galleries, and timeline views for structured data
- **Real-Time Collaboration** — Multiplayer editing with cursor presence and comment threads
- **Knowledge Graph** — Visual graph explorer showing relationships across all team content
- **Powerful Search** — Full-text search with filters, tags, and semantic search
- **Templates** — Reusable page templates for meetings, PRDs, retrospectives, and more
- **Integrations** — Connect with Slack, GitHub, Figma, Linear, and 50+ tools
- **Self-Hosted Option** — Deploy on your own infrastructure for complete data control

## 🖥 Landing Page Sections

| Section | Description |
|---|---|
| **Hero** | Bold headline, subtitle, primary/secondary CTAs, animated stickers |
| **Features** | Grid of key capabilities with icons and descriptions |
| **Showcase** | Product screenshots from Wikimedia Commons illustrating collaboration |
| **Stats** | Trust metrics (active users, documents, integrations, uptime) |
| **Pricing** | Free / Team / Enterprise tier cards with feature comparison |
| **CTA Banner** | Final call-to-action with demo request |
| **Footer** | Multi-column footer with product, resources, company links |

## 🛠 Design System

This landing page is built from a [DESIGN.md](https://github.com/nousresearch/design-md) token specification. The entire visual language is expressed as CSS custom properties scoped to `:root`, making global theming a one-liner:

```css
--primary: #0075de;
--secondary: #213183;
--canvas: #ffffff;
--ink: #000000;
--font-display: 'Inter', -apple-system, BlinkMacSystemFont, ...;
--radius-md: 8px;
--space-section: 96px;
```

### Design Tokens Used

- **Colors** — 15+ semantic color tokens (primary, surfaces, accent palette)
- **Typography** — Inter font family with display/body distinction
- **Spacing** — 10-step scale (`--space-xxs` through `--space-section`)
- **Radii** — 6-step border-radius scale
- **Layout** — 1200px max-width container, sticky top nav

## 📦 Getting Started

### Preview Locally

```bash
# Clone the repository
git clone https://github.com/chaitanyame/wikibase-landing-page-designmd.git
cd wikibase-landing-page-designmd

# Open the landing page (no build step — plain HTML/CSS)
open index.html
# or: xdg-open index.html   (Linux)
# or: start index.html      (Windows)
```

### Fetching Images (Utility)

The repo includes `fetch_images.py`, a utility that searches Wikimedia Commons for CC-licensed knowledge management and collaboration imagery:

```bash
# Install dependencies (Python 3 stdlib only — no pip required)
python3 fetch_images.py

# Output: URLs to CC-licensed images you can use in the landing page.
```

This script searches terms like "team knowledge management", "collaboration workspace", "project dashboard", and "knowledge base" against the Wikimedia Commons API.

## 🌐 Deployment

The landing page is a single `index.html` file with zero dependencies — deploy anywhere:

| Platform | Instructions |
|---|---|
| **Vercel** | Push to GitHub, Vercel detects `index.html` automatically |
| **Netlify** | Drag `index.html` into Netlify Drop or connect repo |
| **GitHub Pages** | Push to `gh-pages` branch or use `/docs` folder |
| **Any static host** | Copy `index.html` + `fetch_images.py` to any web server |

A `.vercel` file is included for Vercel deployment.

## 🏗 Tech Stack

| Layer | Technology |
|---|---|
| **Markup** | Semantic HTML5 |
| **Styles** | CSS with custom properties (design tokens) |
| **Typography** | Inter (Google Fonts) |
| **Imagery** | Wikimedia Commons (CC-licensed) |
| **Spec** | DESIGN.md token specification |
| **Deployment** | Vercel-ready, zero build step |

## 📄 License

MIT © Chaitanya Mehandru

---

*Landing page design for the WikiBase knowledge management platform. Built from a DESIGN.md token spec.*
