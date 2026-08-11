# دليلك السياحي الذكي | Your Smart Travel Guide

A bilingual (Arabic/English) Saudi tourism guide covering 8 destinations, built as a single self-contained HTML file — no build step, no server, no dependencies to install.

**Track:** Hackathon Track 3A — Local Guide, Saudi Local Heritage.

## Features

- **8 destinations**: Jeddah, Riyadh, Abha, Hail, Madinah, Eastern Province, Diriyah, AlUla — each with its own color theme.
- **Full bilingual UI**: every string, place, and listing exists in both Arabic and English, with automatic RTL/LTR switching.
- **Places**: real, verified descriptions, opening hours, and Google Maps links for every landmark, with photo galleries and auto-advancing carousels. Places that sit physically inside another (e.g. Nassif House inside Historic Jeddah) are nested as drill-down "highlights" rather than flat entries.
- **Dining, Hotels, Gyms**: curated local and international restaurants, real hotels, and real gyms per city, each with ratings and Google Maps links.
- **Famous Mosques** (Madinah only): a dedicated section for Madinah's most notable mosques beyond the Prophet's Mosque.
- **No hallucinated facts**: every hour, name, and link was verified through live research rather than generated from memory. Where an exact detail (like precise hours) couldn't be confirmed, the copy says so honestly instead of inventing specifics.

## Running it

This is a single HTML file — no install, no build:

1. Open `saudi-tourism.html` directly in a browser (double-click it, or use a local static server if your browser blocks local file access to the `photos/` folder).
2. That's it. React, ReactDOM, and Babel are all loaded from CDN and the JSX is transformed in-browser at load time.

## Project structure

```
saudi-tourism.html   — the entire app: markup, styles, and React component (JSX, in-browser Babel)
photos/               — photos for each destination, one subfolder per place
  JEDDAH/
  RIYADH/
  ABHA/
  HAIL/
  MADINAH/
  EASTERN PROVINCE/
  DIRIYAH/
  ALULA/
```

## Tech

- React 18 + ReactDOM (UMD builds via CDN)
- Babel Standalone for in-browser JSX transformation (`<script type="text/babel">`)
- Plain CSS (custom properties for per-city theming), no framework
- No backend, no build tooling, no package manager required
