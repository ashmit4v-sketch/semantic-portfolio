# Semantic HTML5 & Accessible Portfolio

A multi-page personal portfolio built with semantic HTML5, WAI-ARIA landmarks, keyboard-navigable forms, and technical SEO metadata.

## Files

- `index.html` — Home page with hero introduction, core skills, highlighted work, and availability callout
- `about.html` — Background, education timeline, and accessible skills matrix table
- `projects.html` — Project case studies structured with `<article>`, `<figure>`, and `<figcaption>`
- `contact.html` — Accessible, tab-navigable contact form with `<fieldset>`, `<legend>`, `<label>`, `aria-describedby`, and a live status region
- `styles.css` — High-contrast, responsive stylesheet with visible `:focus-visible` outlines and a skip-to-content link
- `assets/` — Local SVG illustrations with descriptive titles and explicit dimensions
- `robots.txt` — Search crawler rules for local/deployed SEO audits

## Customize Your Details

Search and replace these placeholder details across the HTML files before submitting:

1. `Alex Rivera` → Your full name
2. `alex.rivera@example.com` → Your email address
3. Update the bio, education dates, and project descriptions in `index.html`, `about.html`, and `projects.html`.

## How to Preview & Run Chrome Lighthouse

Lighthouse audits require serving the site over `http://localhost` (rather than `file://`).

1. Open a terminal inside this folder and run:
   ```powershell
   python -m http.server 8000
   ```
2. Open Google Chrome and visit `http://localhost:8000`.
3. Press `F12` (or right-click → **Inspect**) and open the **Lighthouse** tab.
4. Select **Accessibility** and **SEO**, then click **Analyze page load**.
