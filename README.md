# Hexcodes.link

Hexcodes.link is a single-page static web app that displays all 216 web-safe hex color codes as clickable swatches. Selecting a swatch updates the page background, shows the hex value, and lets you copy it to the clipboard.

## Live Site

- https://tools.allcapsjoe.com/hexcodes/

## How It Works

- The app generates the 216-color grid in the browser at runtime
- The selected color is stored in the URL hash for shareable links
- Text contrast automatically switches between black and white based on color brightness

## Stack

- HTML5
- Vanilla JavaScript with jQuery 1.10.2
- Bootstrap 2.1.1
- clipboard.js
- Font Awesome 4.4.0
- GitHub Actions for changelog maintenance

## Local Use

Open `index.html` directly in a browser, or serve the repo from any static file server.

## Project Status

This repo is the static version of the site. `index.cfm` is kept only as historical reference and is not the source of truth for current behavior.

## Repo Notes

- `index.html` is the production entry point
- `index.cfm` is preserved for historical reference only
- `.github/workflows/update-changelog.yml` updates `CHANGELOG.md` on push and release events

## License

MIT
