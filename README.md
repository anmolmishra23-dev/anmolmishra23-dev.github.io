# anmolmishra23-dev.github.io

Personal portfolio website — a single static HTML page, hosted on GitHub Pages.
The design is an engineering-drawing "blueprint": drafting grid, numbered
sheets (`01 / about` …), a title block, project plates and a code-card hero.
It has two themes, blueprint (navy) and paper (light). No framework, no build step.

## About

I'm Anmol Mishra, a full-stack developer based in Gurugram, India.
I work primarily with Laravel and Next.js, and I'm currently leading
development on Imagive AI at Ekaleido Innovations.

- **Live site:** https://anmolmishra23-dev.github.io
- **GitHub:** https://github.com/anmolmishra23-dev
- **Email:** anmolmishra2304@gmail.com
- **LinkedIn:** https://linkedin.com/in/anmolmishra23

## Stack

- HTML5
- Hand-written CSS (custom properties for the blueprint / paper themes) inlined in `index.html`
- Vanilla JavaScript: theme toggle (saved in `localStorage`), typewriter,
  active-section nav, copy-email, resume download, Intersection Observer reveals
- Google Fonts: IBM Plex Sans, IBM Plex Mono

## Run locally

This is a single-file static site. To run locally, just open `index.html`
in a browser, or serve the directory with any static server:

```bash
# Python 3
python3 -m http.server 8000

# Node
npx serve .
```

Then visit `http://localhost:8000`.

## Editing

There is no build step. All styles live in the `<style>` block in `index.html`;
colours are CSS custom properties on `[data-theme="blueprint"]` and `[data-theme="paper"]`.

The FAQ section's visible text must stay in sync with the `FAQPage` JSON-LD in
the `<head>` — Google requires structured-data answers to match on-page content.

Static assets: `Anmol-Mishra-Resume.pdf` (linked from the nav, hero and contact
section — replace the file to update it) and `profile.jpg` (photo in the About
title block), plus `logo-ekaleido.png` and
`logo-riveyra.png` (company logos in the experience section, taken from each
company's official website). `shot-imagive.jpg`, `shot-traffix.jpg` and `shot-dghrd.jpg` are
homepage screenshots of the live projects, shown in browser frames.
`og-image.png` (1200×630) is the link-preview image for LinkedIn, WhatsApp, X etc.
`404.html` is GitHub Pages' custom not-found page.

## Deploy

Deployed automatically via GitHub Pages from the `main` branch.
