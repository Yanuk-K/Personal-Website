# Yeunwook Kim

A 1-bit portfolio built as a fixed, non-scrolling instrument panel over a live, Bayer-dithered BGA.

Five pages: **Index**, **Profile**, **Experience**, **Coffee**, **Contact**.

## Design

- 1040 px centred HUD on a dark 1-bit field; no page scroll.
- Times New Roman at rest — no webfonts, no images, no icon fonts. The ASCII transition uses the system monospace.
- Outlined section numerals, tracked micro-labels, large display type.
- Page changes turn the whole HUD — nav, rail, page, footer — into monospace ASCII, then dissolve out and retype the next page through a Bayer-ordered wipe before returning to crisp Times.
- Hash deep links: `#index`, `#profile`, `#experience`, `#coffee`, `#contact`. Back/forward handled.

## Background

- Procedural 1-bit BGA on a 2D canvas: light shafts, horizon, perspective floor, drifting bands.
- Thresholded against an 8×8 Bayer matrix, then upscaled with `image-rendering: pixelated`.
- Buffer capped at 160k pixels; ~24 fps desktop, ~18 fps mobile.
- Paused under `prefers-reduced-motion` (single static frame).

## Optimisation

- One static HTML file; no framework runtime in the shipped page.
- Build output ~56 KB / 16 KB gzip.
- No horizontal or vertical overflow at 390, 1440, or 1920.
- Transitions render to a single overlay canvas and use `opacity` for fades; finished frames are cancelled.
- Reduced motion: static field and instant page switches; the ASCII mode is skipped.

## Accessibility

- Skip link to `#stage`.
- `aria-current="page"` on the active nav item.
- Real `href` anchors for every page.
- Visible focus styles; decorative canvases and numerals are `aria-hidden`.
- Keyboard: ←/→ and ↑/↓ move between pages.

## Content

- Profile: UC San Diego, interests, skills.
- Experience: Miramarket (Founder), EIOB, C&C I Motiv, Republic of Korea Air Force, Freelance, RealToken.
- Coffee: all 8 recipes — OXO Lungo/Soup, Aeropress Hoffman/Tricolate, Namja V60, V60 500 ml, B75 18 g and 20 g — each with dose, water, temperature, pours, and 1Zpresso K-Ultra clicks. Recipe changes use the same HUD-wide ASCII transition.
- Coffee includes the 1-bit dithered V60 pour-over animation (campfire-style canvas, 160×200, paused when hidden).
- Profile: Hugging Face repos (ROCm / Strix Halo).
- Contact: email, GitHub, LinkedIn, X, Bandcamp, résumé.

## Stack

- Static HTML, vanilla JS, Vite.
- No runtime dependencies.

## Development

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
```

Output is a single `dist/index.html` (plus the `200.html` fallback).
