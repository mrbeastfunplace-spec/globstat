# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-page portfolio/marketing website for **GlobalStrat Marketing Company**. Built in pure HTML5, vanilla CSS3, and vanilla JavaScript — no build tools, bundlers, frameworks, or package manager.

## Running the Site

No build step. Open `index.html` directly in a browser, or serve via any static HTTP server:

```bash
python -m http.server 8000
# or
npx http-server .
```

## Architecture

The entire site lives in a single file: **`index.html`** (~956 lines). CSS is in a `<style>` block and JavaScript is in a `<script>` block at the bottom — no external JS/CSS files.

**Page sections (in order):**
1. Intro splash screen (2.8s loading animation)
2. Fixed navbar with scroll-aware styling
3. Hero with animated canvas particle system
4. Stats with scroll-triggered counter animations
5. About section
6. Results / case study cards
7. Client brand logos grid (`/clients/` directory)
8. Portfolio grid (Instagram links)
9. Testimonials
10. CTA banner + footer
11. Floating phone button (appears on scroll)
12. 4-step lead capture modal form → Telegram bot

**Design tokens (CSS variables):**
```
--navy: #060B27  --blue: #1E50E2  --cyan: #00C6FF
--navy2: #0A1245 --blue2: #2979FF --cyan2: #00B4D8
```

**Fonts:** Inter, Space Grotesk, Barlow Condensed (Google Fonts CDN)

**Responsive breakpoints:** 1100px, 768px

## Key Technical Details

**Lead capture form** sends data to a Telegram bot. The bot token and chat ID are hardcoded as JS constants `TG_TOKEN` and `TG_CHAT` near the bottom of the `<script>` block.

**Canvas animation:** 90 particles with physics simulation runs on the `#bgCanvas` element behind all content.

**Scroll reveals:** `IntersectionObserver` drives `.reveal` class animations throughout the page.

**Missing assets:** Four client logo files referenced in HTML are absent from `/clients/`:
- `oriental-university.png`, `mobi-center.png`, `iclean.png`, `sogdiana-intellect.png`
