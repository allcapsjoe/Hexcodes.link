# Hexcodes.link

[Hexcodes.link](http://hexcodes.link)

A web tool for web developers and designers to visualize all 216 web-safe hex color codes and preview how background and text colors contrast against each other. Click any color swatch to change the page background. The selected hex code can be copied to clipboard.

## How It Works

The site is a single-page static HTML/JS app — no server required. On load, JavaScript generates a grid of 216 web-safe color swatches (colors built from `00`, `33`, `66`, `99`, `CC`, `FF` steps across R, G, and B). Clicking a swatch sets the page background and shows the hex code in a copy field. Text contrast (black vs. white) is auto-detected based on background brightness.

## Stack

- HTML5 / vanilla JS
- Bootstrap 2.1.1
- jQuery 1.10.2
- clipboard.js
- Font Awesome 4.4.0
- Google Analytics

## History

- **2012** — Originally launched at `hexcod.es`
- **~2013** — Domain lost (Spanish residency requirement to re-register `.es`); relaunched at `hexcodes.link`
- **Originally built with ColdFusion** (`index.cfm`); converted to pure static HTML/JS (`index.html`) in 2026 — no server-side dependencies remain

## Files

| File | Purpose |
|---|---|
| `index.html` | Main application (entry point) |
| `index.cfm` | Original ColdFusion source (kept for reference) |
| `CHANGELOG.md` | Version history |
| `jquery.url.js` | URL anchor parsing (reads hex from URL hash) |
| `clipboard.min.js` | Copy-to-clipboard functionality |
| `animate.css` | CSS animations for copy feedback |
| `.github/workflows/update-changelog.yml` | Auto-updates CHANGELOG.md on push/release |
