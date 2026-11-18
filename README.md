# Bright Future Youth Initiative

The Bright Future Youth Initiative (BFYI) website is a responsive, static website for a community-based organisation in Kampala, Uganda. It presents BFYI's programmes, impact, story, leadership, and youth registration information.

## Features

- Responsive landing page with programme, impact, and get-involved sections
- About, team/management, and organisation story pages
- Youth registration form for digital skills, mentorship, and entrepreneurship programmes
- Client-side navigation menu, dropdowns, scroll animations, counters, and modal dialogs
- WhatsApp contact links and social sharing metadata
- Local browser storage for registration submissions

## Pages

| Page | File | Purpose |
| --- | --- | --- |
| Home | [`index.html`](./index.html) | Organisation overview, programmes, impact, and contact sections |
| Our team / management | [`management.html`](./management.html) | Leadership information |
| Our story | [`story.html`](./story.html) | BFYI background, values, and history |
| Youth registration | [`register.html`](./register.html) | Programme application form |

## Project structure

```text
.
├── index.html
├── management.html
├── register.html
├── story.html
├── script.js
├── styles.css
└── assets/
    ├── logo.png
    ├── logo.svg
    ├── anibellah-ampaire.jpg
    └── anibellah-ampaire.png
```

## Run locally

This project has no build step or package dependencies. Serve the folder with any static web server, then open the local address in a browser.

For example, with Python installed:

```bash
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

Opening `index.html` directly also works for most features, but a local server is recommended for consistent browser behavior.

## Registration data

The registration form currently saves submissions to the browser's `localStorage` under the key `bfyiRegistrations` and provides a WhatsApp link for sending the applicant's details. It is not connected to a server or database, so submissions are limited to the browser and device where they are entered.

Before using the form in production, connect it to a secure backend or form service and add appropriate privacy and data-retention information.

## External resources

The site references Google Fonts, Font Awesome, and selected Unsplash images over the network. An internet connection is required for those remote resources to load.

## Deployment

Because this is a static site, it can be deployed to GitHub Pages, Netlify, Vercel, Cloudflare Pages, or any web server that serves HTML, CSS, JavaScript, and image files.
