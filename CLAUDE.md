# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static marketing website for **Aceitera Chiapaneca La Palma**, a palm oil extraction cooperative in Chiapas, Mexico. Built on the [Spectral template by HTML5 UP](https://html5up.net/spectral) with custom branding layered on top.

## Commands

```bash
npm install       # Install dependencies (Vite only)
npm run dev       # Start dev server with hot reload
npm run build     # Build to dist/
npm run preview   # Preview production build locally
```

No test or lint commands are configured.

## Architecture

This is a **single-page site** — all content lives in `index.html`. The key architectural distinction is the split between template code and custom project code:

| Layer | Files | Purpose |
|---|---|---|
| Template base | `public/assets/css/main.css`, `public/assets/sass/` | Spectral theme — avoid modifying |
| Custom branding | `public/assets/css/palma.css` | Project colors, typography, layout overrides |
| Behavior | `public/assets/js/main.js` | Mobile menu toggle, scroll effects (jQuery) |
| Content | `index.html` | All page sections (nav, banner, nosotros, valores, contacto, etc.) |

Vite's role is minimal: it copies `public/` assets to `dist/` and bundles `index.html` for production. There is no JS module system — all scripts load as globals via `<script>` tags.

**Color tokens defined in `palma.css`:** amber `#C97D0A`, deep brown `#A86200`, dark green `#1E3D0F`, near-black `#121E0A`.

**Fonts:** Playfair Display (headings) + Lato (body), loaded from Google Fonts in `index.html`.

**Responsive breakpoints** (defined in `breakpoints.min.js`): xsmall ≤480px, small 481–736px, medium 737–980px, large 981–1280px, xlarge 1281–1680px.

The `dist/` folder is the production build output — commit it only if deploying via static file hosting that reads from `dist/`.
