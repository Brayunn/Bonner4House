# Bonner for House District 68 — Campaign Website Redesign

Built with **AstroJS**, inspired by the bold, colorful aesthetic of Zohran Mamdani's NYC mayoral campaign.

## Quick Start

```bash
npm install
npm run dev      # Development server at localhost:4321
npm run build    # Build for production
npm run preview  # Preview production build
```

## Adding Your Images

Place images in the `public/images/` folder. The site references these filenames:

| Filename | Used On | Description |
|---|---|---|
| `jonathan-bonner-hero.jpg` | Home (hero) | Primary candidate headshot/portrait |
| `jonathan-community.jpg` | Home ("Why I'm Running") | Jonathan engaging with community |
| `jonathan-portrait.jpg` | About page | Formal or semi-formal portrait |

The site gracefully falls back to styled placeholders if images aren't found.

## Design System

**Inspired by Mamdani's campaign aesthetic:**
- Bold drop-shadow text effects
- Hand-lettered display typography (Dela Gothic One)
- Vibrant primary colors: royal blue, marigold, hot orange
- Thick border "card" components with comic-book shadows
- Animated scrolling marquee banners
- Retro patterns (stripes, dots)

**Color palette:**
- Royal Blue: `#1a3fa0`
- Marigold: `#f5a623`
- Hot Orange: `#ff6b35`
- Cranberry: `#d92b4b`
- Sunshine: `#ffe066`
- Teal: `#0bbfad`

## Pages

- **/** — Home with hero, issues preview, stats, CTA
- **/about** — Jonathan's biography and credentials
- **/issues** — Full platform (5 issue areas)
- **/get-involved** — Donate, volunteer form, events
- **/contact** — Contact form and campaign info

## Deployment

The `dist/` folder contains the static build, ready for any hosting provider (Netlify, Vercel, Cloudflare Pages, etc.).
