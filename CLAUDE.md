# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

"A Tuesday" (page title "Choose Your Own Day") is a click-through, choose-your-own-path webcomic. It is a static site with no build step, no package manager, no tests and no linter: plain `index.html` + `style.css` + `story.js` + `engine.js`, plus PNG art in `images/`. It is served by GitHub Pages from `master` at the domain in `CNAME`, so **pushing to `master` makes changes live**.

The owner edits a local, non-git copy on her Mac and only pushes to GitHub when she wants something to go live. Don't push to `master` or open PRs unless asked.

## Running locally

Serve the repo root over HTTP (needed for audio and clipboard; `file://` mostly works otherwise):

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

- A password gate (inline script at the bottom of `index.html`) blocks the page until the password is entered; it is remembered in `sessionStorage` (`tuesday_auth`).
- The current page is saved in `localStorage` (`tuesday_page`) and powers the splash "resume" button. Clear it to reset.
- `audio/` (background music referenced by `#bg-music`) is not in the repo; it is gitignored and kept locally.
- Below a rendered spread width of 600px (`BREAKPOINT` in `engine.js`) a "too small" overlay covers the comic; test at desktop widths.

## Architecture

**`story.js`** is pure data: a single global `story` object with `start: 'splash'` and `pages` keyed `spread_NN`. Each page has:
- `image`: the full spread art.
- `bubbles`: narration text typed out in order. Positioned with percentage `left/top/width/height` + `rotation` relative to the spread image, or `type: 'polygon'` with `points` (text is word-wrapped across horizontal slots computed from the polygon, see `distributeWords`/`typePolygonBubble`).
- `wdyd` (optional): the "what do you do?" art shown after bubbles finish. `animate: false` disables the wiggle, `delay` waits before showing, `transformOrigin` sets the wiggle pivot.
- `overlays` (optional): extra animated art fired by `trigger` (`bubble-start` / `bubble-end` with a bubble `index`, or `before-choices` / `after-choices`), with optional `delay`. The `jitter` value is a CSS class in `style.css` that defines the animation (`jitter-a/b/c`, `twinkle-*`, `z-seq-1..5`, `beep`, `vibes-pulse`, `jitter-eek`, ...). New animation types need a matching `.overlay.<name>` rule; `triggerOverlay` skips the opacity fade-in for `twinkle`, `z-seq` and `beep` because their keyframes control opacity.
- `choices`: invisible `.hotspot` buttons at percentage positions with `next` page id, plus `src` art. The hover frame is derived by replacing the trailing `a.png` with `b.png`, so option art must come in `...a.png` / `...b.png` pairs. `next: 'splash'` returns to the title screen.

Page order in `story.js` is not narrative order; follow `next` links. Some assets are shared across spreads (e.g. `Spread_19-20-23-*`).

**Art convention:** overlay, wdyd and option-bubble PNGs are exported at the full spread canvas size and stacked with `.overlay { left:0; top:0; width:100% }`, so they line up with the spread without per-image positioning. The `left/top/width` on choices only place the clickable hotspot (and the hover scale origin), not the art. Positions are percentages so everything scales with the spread; font size scales via the `--font-scale` CSS variable set by a `ResizeObserver` on `#spread`.

**`engine.js`** runs top to bottom as a plain script (no modules) and relies on `story` being a global loaded first. Flow: `renderPage(id)` fades the stage, swaps the image, clears text/hotspots/overlays, then `typeBubbles` → `showWdyd` → `showChoices`. Clicking the spread during typing skips to the full text. `pageHistory` backs the Back button. Menu (music/SFX toggles, restart, about), the color die (`btn-die`, randomizes body background color), hover frame-swap helpers (`addHoverAnim`, `addBubbleHover`, `addToggleHover`) and the small-screen overlay also live here.

**Coordinate helper (dev only):** `setCoords(true)` in the browser console (or in `engine.js`) shows a crosshair, the spread id/width, and click-to-copy `x% y%` percentages for placing bubbles and hotspots. While it is on, clicks don't skip typing. It must be `setCoords(false)` before going live. Other dev shortcuts to check before a push: the Start button should go to `spread_01`.

## Asset tooling (`scripts/`, `tools/`)

These run on the owner's Mac against source PSDs, not as part of the site:
- `scripts/run_export.sh <file.psd>` drives Photoshop with `export_layers.jsx` to export each leaf layer as a full-canvas PNG. `import_layers.jsx` (run from Photoshop's File > Scripts > Browse...) rebuilds a PSD from such a folder.
- `scripts/replace_white.py <folder> <RRGGBB>` (or `run_replace_white.sh`) recolors pure-white pixels in PNGs to a given color (typically the paper color `F4EAD8`), writing to a `_recolored` sibling folder. Needs Pillow + numpy. See `scripts/README_replace_white.md`.
- `tools/coords/` is a standalone copy of the coordinate helper for other projects.
