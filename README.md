# Thread & Fold

A single-page landing site for **Thread & Fold**, a bespoke bookbinding studio. Built as a static, dependency-free page — hand-stitched thread motifs, a real four-step binding process, and a commission request form.

## Preview

Open `index.html` directly in any browser — no build step required.

## Tech stack

- Plain **HTML5**
- Plain **CSS3** (custom properties, CSS Grid/Flexbox, no framework)
- Vanilla **JavaScript** (form handling only)
- **Google Fonts**: [Fraunces](https://fonts.google.com/specimen/Fraunces), [Inter](https://fonts.google.com/specimen/Inter), [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono)

No package manager, no bundler, no build tools.

## Project structure

```
.
├── index.html   # Everything: markup, styles, and script in one file
└── README.md
```

## Features

- Fully responsive layout (mobile → desktop)
- Sticky nav with scroll-anchored links
- Animated SVG hero graphic (stitched spine motif)
- Four-stage process section (Fold → Sew → Case → Press)
- Editions gallery with hover states
- Commission request form (client-side only — see below)
- Respects `prefers-reduced-motion`
- Visible keyboard focus states throughout

## Running locally

Just open the file:

```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Or serve it with any static server, e.g.:

```bash
npx serve .
```

## Deployment

Since this is a static file, it can be deployed to any static host with zero configuration:

- **GitHub Pages** — push to a repo, enable Pages on the `main` branch
- **Netlify / Vercel** — drag and drop the folder, or connect the repo
- **S3 / Cloudflare Pages** — upload `index.html` as-is

## Form behavior

The commission form in `index.html` currently only handles submission client-side (it updates the button text to "Request sent" and does not send data anywhere). To make it functional, wire the `<form>` up to a backend endpoint, a form service (e.g. Formspree, Netlify Forms), or your own serverless function.

## License

Add a license of your choice (e.g. MIT) before publishing publicly.
