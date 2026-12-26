# Meyrina Tamaryska Sirait — Web Portfolio

A responsive, static client web portfolio built from the CV of **Meyrina Tamaryska Sirait, S.Kom** (HR & GA Officer).

## Features
- Editorial, human-centered HR aesthetic with **Light & Dark** theme toggle (persisted in `localStorage`)
- Extracted portrait headshot and direct **Download CV (PDF)** button
- Interactive responsibility filter (`All`, `Operations`, `Training & TNA`, `MCU & SMK3`, `Payroll & Data`) for her current HR & GA Officer role
- One-click copy button for email
- Client-side contact form that prepares a pre-filled email draft (`mailto:`)
- Print-ready stylesheet (`Print Profile`)
- Zero build step — pure HTML, CSS, and vanilla JavaScript

## Project Structure
```text
.
├── index.html
├── styles.css
├── script.js
└── assets/
    ├── profile.jpg
    └── Meyrina-Tamaryska-Sirait-CV.pdf
```

## Local Preview
Open `index.html` directly in a browser, or run a quick local server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deployment
Push to GitHub and enable **GitHub Pages** (`Settings → Pages → Deploy from branch: main / root`), or deploy directly to Netlify / Vercel / Cloudflare Pages as a static site.
