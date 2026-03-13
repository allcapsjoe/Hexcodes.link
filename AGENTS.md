# AGENTS.md

Instructions and context for AI agents working on this repository.

## What This Project Is

Hexcodes.link is a single-page static web app that displays all 216 web-safe hex color codes as clickable swatches. Clicking a swatch sets the page background color and shows the hex value in a copy-to-clipboard field. Text contrast (black vs white) is automatically calculated based on background brightness.

## Entry Point

`index.html` is the sole entry point. There is no build step, no bundler, and no package manager. Open it directly in a browser or serve it from any static host.

`index.cfm` is the original ColdFusion version kept for historical reference. Do not use it as the source of truth.

## Key Architecture Decisions

- The 216-color array is defined as a JS variable `colors` in `index.html`
- The color grid (`.thehex` anchor elements) is generated at runtime inside `$(document).ready()` by the `for` loop that builds HTML for `#colorGrid`
- All ColdFusion server-side logic (`cfloop`, `cfoutput`, `cfset`, `cfif`) has been replaced with equivalent JavaScript in `index.html`
- The `isDark()` function determines text color (white or black) for each swatch based on RGB brightness
- URL hash (`window.location.hash`) is used to share a specific color (for example `#FF6600`)

## Dependencies

| Library | Version | Source |
|---|---|---|
| jQuery | 1.10.2 | CDN |
| Bootstrap | 2.1.1 | CDN |
| Font Awesome | 4.4.0 | CDN |
| clipboard.js | local | `clipboard.min.js` |
| jquery.url.js | local | `jquery.url.js` |
| animate.css | local | `animate.css` |

## GitHub Actions

`.github/workflows/update-changelog.yml` runs on push to `master` and on release publish. It updates `CHANGELOG.md`:
- On push: finds the merged PR and appends its title and body to `[Unreleased]`
- On release: converts `[Unreleased]` into a versioned section with the release tag and date

`CHANGELOG.md` must always have a `## [Unreleased]` section or the workflow will fail.

## Mobile Responsive Layout

Bootstrap 2's `bootstrap-combined.min.css` already includes responsive CSS that stacks `.span*` columns at 767px and below. The viewport meta tag is required for mobile browsers to render at device width.

The following mobile adjustments are in place inside the `<style>` block in `index.html`:

```css
@media (max-width: 767px) {
    #infobox { margin-top: 0 !important; }
    #thefield { width: 120px; margin-left: 0; }
    .span1 { min-height: 44px; line-height: 44px; font-size: 11px; padding: 0 4px; }
}
```

The scroll animation is gated behind `$(window).width() > 767` so it only runs on desktop.

## Things to Watch Out For

- Bootstrap 2.x uses `.span*` grid classes, not `.col-*`
- `index.cfm` still exists and should not be deleted because it is kept as historical reference
- The viewport meta tag (`width=device-width, initial-scale=1`) is required for responsive behavior and should not be removed
