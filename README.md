# Britain Elects style

One source of truth for colours, type and chart rules across every Britain Elects project.

**Style guide:** https://glasgow46239.github.io/style/

## The one rule

Edit **`tokens.json`** for colours and type (and `be-map.css` for map panels). On push, a GitHub Action runs `build.py`, which regenerates:

| File | Used by |
|---|---|
| `be.css` | CSS custom properties (`--be-lab`, `--be-lab-text`, `--be-lab-on`, `--be-font`…) plus `be-c-*` / `be-bg-*` classes |
| `be.js`  | `window.BE` — `BE.setResult(panel, win, prev)`, `BE.fill('Lib Dem')`, `BE.text('ldem')`, `BE.name('grn','analysis')`, `BE.signal('negative')` |
| `be-map.css` | Hand-written. Shared map results/history panels (le2026, learchive, Britain Predicts) |
| `index.html` | The style guide page (reads `be.js`, so it always matches) |

Python projects (benma) fetch `tokens.json` directly — see `brand.py` in that repo.

## Linking a project

```html
<link rel="stylesheet" href="https://glasgow46239.github.io/style/be.css">
<script src="https://glasgow46239.github.io/style/be.js"></script>
```

Changes go live everywhere on the next page load. To freeze a project on a version, tag a release here (`v1.0.0`) and link
`https://cdn.jsdelivr.net/gh/glasgow46239/style@v1.0.0/be.js` instead.

## Dark backgrounds

Pages are light by default. `<html data-theme="dark">` switches to the dark-background values; `data-theme="auto"` follows the reader's system setting.

## Logo

`logo/mark.svg` (light backgrounds), `logo/mark-dark.svg` (dark/broadcast), `logo/mark-mono-black.svg`, `logo/mark-mono-white.svg`. Logo colours are fixed brand colours, deliberately separate from the party palette.

Wordmark and badge (text outlined, set in Special Gothic, the headline font):

| File | Use |
|---|---|
| `logo/wordmark.svg` | Default. White cross in a black square, black name. Light backgrounds. |
| `logo/wordmark-dark.svg` | Colour cross in a white square, white name. Dark backgrounds and broadcast. |
| `logo/wordmark-mono-black.svg` / `-mono-white.svg` | One colour, plain cross. |
| `logo/badge.svg` / `badge-dark.svg` | Stacked badge for square spaces and the corner of a stream. |
| `logo/icon.svg` / `icon-colour.svg` | The square alone: favicons and avatars. |

Each wordmark and badge also has a `-ben-walker` version for broadcast and the Substack, and every file has a transparent PNG in `logo/png/`. The colour cross only appears inside a white square or on its own; never small in a black square. `tools/make_logos.py` rebuilds the SVGs and the PNGs (needs static Special Gothic instances and Playwright's Chromium).

## Text on a party colour

Type set on a party fill (tiles, chips, labels) uses `--be-<party>-on` in CSS or `BE.on('ldem')` in scripts.
It is white, or the ink (#1A1A1A) wherever the ink reads better: today that is Lib Dem, Reform, Green,
SNP, Others and Independent. build.py works it out from each fill, so a colour change keeps it right.
