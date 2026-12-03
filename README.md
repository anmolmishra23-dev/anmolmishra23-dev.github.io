# anmolmishra23-dev.github.io

Personal portfolio website — a single static HTML page, hosted on GitHub Pages.
The layout takes its cues from [developerFolio](https://github.com/saadpasta/developerFolio)
(greeting, "what I do", experience cards, big projects, education, reach-out),
rebuilt without React or a build step.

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
- Hand-written CSS (custom properties for the light / dark themes) inlined in `index.html`
- Vanilla JavaScript: dark-mode toggle (saved in `localStorage`), typewriter,
  back-to-top button, Intersection Observer scroll reveals
- Google Fonts: Montserrat, JetBrains Mono
- Tech icons from [devicon](https://devicon.dev) and [Simple Icons](https://simpleicons.org) via jsDelivr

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
colours are CSS custom properties on `:root` (light) and `[data-theme="dark"]`.

The FAQ section's visible text must stay in sync with the `FAQPage` JSON-LD in
the `<head>` — Google requires structured-data answers to match on-page content.

Static assets: `Anmol-Mishra-Resume.pdf` (linked from the nav, hero and contact
section — replace the file to update it) and `profile.jpg` (photo used on the
About-me profile card), plus `logo-ekaleido.png` and
`logo-riveyra.png` (company logos on the experience cards, taken from each
company's official website). `shot-imagive.jpg` and `shot-dghrd.jpg` are
homepage screenshots of the two live projects, shown in browser frames.
`og-image.png` (1200×630) is the link-preview image for LinkedIn, WhatsApp, X etc.
`404.html` is GitHub Pages' custom not-found page.

## Deploy

Deployed automatically via GitHub Pages from the `main` branch.
