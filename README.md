# Harvest

A single-page restaurant site for **Harvest** — a vineyard-dining experience at The Marlborough Estate, Rapaura, NZ. Fresh, seasonal & local.

Built as a self-contained `index.html` (Tailwind via CDN, Google Fonts, hotlinked Unsplash/Pexels media).

## Highlights

- **Cinematic video-montage hero** — a Soil → Garden → Fire → Plate story that plays the farm-to-table journey as real footage (growing, harvesting, chopping, grilling, plating, serving, pouring), with a synced progress rail. Clips are lazy-loaded and play only while on screen.
- **The Harvest Experience** — bento grid with live video-background feature cards (charcoal flames, tableside wine pour, the garden).
- **Estate Wine section** — a vineyard hero backdrop with an ambient **sunrise → sunset** day-cycle (animated sun arc + sky wash), a vine-to-glass step rail, and a feathered pour finale.
- **Interaction polish** — press feedback on buttons, an iOS-style sliding mobile drawer, tightened scroll reveals, hover gating for touch, and full `prefers-reduced-motion` support.

## Run locally

It's a static file — open `index.html`, or serve it:

```bash
python3 -m http.server 8753
# then open http://localhost:8753/index.html
```

> Note: the page loads Tailwind, fonts, images and videos from the internet, so it needs an active connection to render fully.
