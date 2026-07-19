# DEXTOD — Marketing Site

Single-file marketing site for Dextod: consented, rights-cleared human activity data for physical AI.

## Contents
- `index.html` — the entire site. No build step, no dependencies to install. Three.js is loaded from a CDN at runtime.

## Run locally
Open `index.html` in any browser. That's it.

## Deploy
Built for Netlify (drag-and-drop or connect this repo):
- The two lead-capture forms (`data-program`, `collection-network`) are Netlify Forms — they activate automatically on the first Netlify deploy and submissions appear in the Netlify dashboard. On any other host the forms show a graceful fallback message instead.
- No environment variables, no server code.

## Notes for handoff
- Scroll-driven intro film (scan → 3D capture rig → lens dive → first-person POV) is all procedural canvas/WebGL; safe to leave untouched.
- Respects `prefers-reduced-motion` and degrades gracefully if WebGL or the Three.js CDN is unavailable.
- Contact: thomas@tfocht.com
