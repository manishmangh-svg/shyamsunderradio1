# AGENTS.md

## Project Overview

A single-page business website for **Shyam Sunder Radio & Electric Works**, a sound service rental business in Ajmer, Rajasthan. Built with TanStack Start and deployed on Netlify.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | TanStack Start |
| Frontend | React 19, TanStack Router v1 |
| Build | Vite 7 |
| Styling | Tailwind CSS 4 |
| Deployment | Netlify |

## Directory Structure

```
public/
  microphone-banner.webp   # Header hero background image
  radio-announcer.webp     # About section and gallery image
  sound-system.webp        # Contact section and gallery image
src/
  routes/
    __root.tsx             # Root layout: sets page title, wraps app in HTML shell
    index.tsx              # Main homepage — all business content lives here
  styles.css               # Global Tailwind imports + CSS variables
  router.tsx               # TanStack Router setup
```

## Architecture Decisions

- **Single-page layout**: All content (services, about, gallery, contact) lives in `src/routes/index.tsx` as one scrollable page. No sub-routes are needed for this business site.
- **Inline styles**: The page uses inline React styles rather than Tailwind utilities to faithfully replicate the original HTML design (gradient backgrounds, hover effects, responsive grid).
- **Static images in `public/`**: The three `.webp` images are served directly from the public folder with absolute paths (`/microphone-banner.webp`, etc.).
- **No shared header/nav**: The root layout (`__root.tsx`) is a minimal HTML shell. The homepage renders its own full-page layout including a custom header with hero image.

## Key Files

| File | Purpose |
|------|---------|
| `src/routes/index.tsx` | Full homepage component — edit this to update content |
| `src/routes/__root.tsx` | Page title and HTML shell |
| `public/*.webp` | Business photos used throughout the site |

## Content Updates

To update business information, edit `src/routes/index.tsx`:
- Services list: the array in the Services section
- About text: the paragraphs in the About section
- Contact details: the Contact section near the bottom
