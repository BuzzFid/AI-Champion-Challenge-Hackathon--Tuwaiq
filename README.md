# دليلك السياحي الذكي | Your Smart Travel Guide

A bilingual (Arabic/English) Saudi tourism guide covering 8 destinations, built as a single self-contained HTML file — no build step, no server, no dependencies to install.

**Track:** Hackathon Track 3A — Local Guide, Saudi Local Heritage.

## Features

- **8 destinations**: Jeddah, Riyadh, Abha, Hail, Madinah, Eastern Province, Diriyah, AlUla — each with its own color theme.
- **Full bilingual UI**: every string, place, and listing exists in both Arabic and English, with automatic RTL/LTR switching.
- **Places**: real, verified descriptions, opening hours, and Google Maps links for every landmark, with photo galleries and auto-advancing carousels. Places that sit physically inside another (e.g. Nassif House inside Historic Jeddah) are nested as drill-down "highlights" rather than flat entries.
- **Dining, Hotels, Gyms**: curated local and international restaurants, real hotels, and real gyms per city, each with ratings and Google Maps links.
- **Famous Mosques** (Madinah only): a dedicated section for Madinah's most notable mosques beyond the Prophet's Mosque.


## Running it

This is a single HTML file — no install, no build:

1. Open `saudi-tourism.html` directly in a browser (double-click it, or use a local static server if your browser blocks local file access to the `photos/` folder).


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

<img width="2582" height="1662" alt="Image" src="https://github.com/user-attachments/assets/6f99a362-38fe-40bf-87f5-a6b9078d5944" />

<img width="2862" height="1768" alt="Image" src="https://github.com/user-attachments/assets/ccfa3101-a92e-4d0b-b427-42435a087323" />
