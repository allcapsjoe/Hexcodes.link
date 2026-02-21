# AGENTS.md

Instructions and context for AI agents working on this repository.

## What This Project Is

Hexcodes.link is a single-page static web app that displays all 216 web-safe hex color codes as clickable swatches. Clicking a swatch sets the page background color and shows the hex value in a copy-to-clipboard field. Text contrast (black vs white) is automatically calculated based on background brightness.

## Entry Point

`index.html` is the sole entry point. There is no build step, no bundler, no package.json. Open it directly in a browser or serve it from any static host.

`index.cfm` is the original ColdFusion version kept for historical reference — do not use it as the source of truth.

## Key Architecture Decisions

- The 216-color array is defined as a JS variable `colors` in `index.html`
- The color grid (`.thehex` anchor elements) is generated at runtime inside `$(document).ready()` by the `for` loop that builds `innerHTML` for `#colorGrid`
- All ColdFusion server-side logic (`cfloop`, `cfoutput`, `cfset`, `cfif`) has been replaced with equivalent JavaScript
- The `isDark()` function determines text color (white/black) for each swatch based on RGB brightness
- URL hash (`window.location.hash`) is used to share a specific color via URL (e.g. `hexcodes.link/#FF6600`)

## Dependencies (all CDN or local, no npm)

| Library | Version | Source |
|---|---|---|
| jQuery | 1.10.2 | CDN |
| Bootstrap | 2.1.1 | CDN |
| Font Awesome | 4.4.0 | CDN |
| clipboard.js | local | `clipboard.min.js` |
| jquery.url.js | local | `jquery.url.js` |
| animate.css | local | `animate.css` |

## GitHub Actions

`.github/workflows/update-changelog.yml` — Runs on push to `master` or on release publish. Automatically updates `CHANGELOG.md`:
- On push: finds the merged PR and appends its title/body to `[Unreleased]`
- On release: converts `[Unreleased]` to a versioned section with the release tag and date

`CHANGELOG.md` must always have a `## [Unreleased]` section or the workflow will fail.

## Mobile Responsive Layout

Bootstrap 2's `bootstrap-combined.min.css` already includes responsive CSS that stacks `.span*` columns at ≤767px. The critical unlock is the viewport meta tag — without it, mobile browsers render at desktop width and responsive stacking never fires.

The following mobile adjustments are in place (in the `<style>` block inside `index.html`):

```css
@media (max-width: 767px) {
    #infobox { margin-top: 0 !important; }   /* prevent JS scroll animation offset */
    #thefield { width: 120px; margin-left: 0; }  /* wider, no cramped margin */
    .span1 { min-height: 44px; line-height: 44px; font-size: 11px; padding: 0 4px; }  /* 44px tap targets */
}
```

The scroll animation (`$(window).scroll`) is gated behind `$(window).width() > 767` so it only runs on desktop.

## Things to Watch Out For

- Bootstrap 2.x uses `.span*` grid classes, not `.col-*` — don't upgrade to Bootstrap 3+ without a full layout rework
- The `web.config` file is IIS-specific; if deploying elsewhere it can be ignored
- `index.cfm` still exists and should not be deleted (historical reference), but should never be the served entry point
- The viewport meta tag (`width=device-width, initial-scale=1`) is required for mobile responsive behavior — do not remove it
