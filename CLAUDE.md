# style

The Britain Elects style guide, served at glasgow46239.github.io/style/ to every project.

## Where things are
- `tokens.json`: **the single source**: party colours (fill, text, fillDark, textDark), positive/negative, neutrals, type, name forms, logo colours. Bump `version` when you change it.
- `build.py` turns it into `be.css` (custom properties: `--be-lab`, `--be-lab-text`, `--be-lab-on`...) and `be.js` (`BE.fill`, `BE.text`, `BE.on`, `BE.name`, `BE.signal`, `BE.neutral`). The Build workflow runs it on push; run it locally before a PR so the diff shows the result.
- `logo/`: wordmark (Special Gothic condensed caps beside the boxed cross), badge, icon, mono variants.
- `be-map.css`, `be-basemap.js`: shared map styling for britainpredicts, learchive and le2026.

## Rules that bite
- Every party colour must work for lines, maps and text, stay distinct from the others (check colour-blind separation) and say whether white or ink text goes on it (build.py works this out).
- benma keeps a fallback copy of tokens.json (`pipeline/brand_tokens.json`); refresh it when colours change.

## The Britain Elects system (same section in all four repos)

Britain Elects is Ben Walker's ("Bobby") UK poll aggregator. Four GitHub repos under glasgow46239:

| Repo | Job | Feeds |
|---|---|---|
| **parser** (private) | Pollster tables (xlsx, ods, pdf) and the hand-built legacy archive -> one long-format master archive (`master/archive/*.csv`) -> tracker CSVs | benma `data/*.csv` (Publish tracker data workflow) |
| **benma** | Smooths each tracker (`pipeline/smooth.py`, settings in `config/smoothing.json`), writes Datawrapper CSVs and the website's JSON (`trackers/<id>/data/page*.json`), fetches the Substack feed (`site/articles.json`). Nightly GitHub Action. | the website (read live from raw.githubusercontent.com), Datawrapper |
| **britainelectsdotcom** | The website (GitHub Pages): homepage, poll tracker, leaders, economy, EU, independence. One shared template, `assets/tracker.js`, configured per page by a JSON block. | readers |
| **style** | The style guide: `tokens.json` -> `be.css` / `be.js` (built by `build.py`), logos, map styles. Served at glasgow46239.github.io/style/ | every page and map project |

Data flows parser -> benma -> website; colours and type flow style -> everything.

### House rules (all repos)
- Work on a branch and open a pull request; never push to main. Bobby merges.
- Party names: General / Analysis / Shorthand (Conservative / the Conservatives / Con, Labour / Labour / Lab, Lib Dem / the Lib Dems / LDem, Green / the Greens / Grn, Reform / Reform / Ref, SNP / the SNP / SNP, Plaid Cymru / Plaid Cymru / PC, Others / the smaller parties / Oth).
- Colours only from the style guide (`BE.fill`, `BE.text`, `BE.on`, `--be-*`). Positive / negative = blue #2A6FB0 / orange #E07A1F (text #B35A0E); never green/red.
- Charts: 2.5px lines with a white halo, dark x baseline with ticks, light gridlines and no y axis line, end/hover markers white with a party-colour ring, labels in HTML not SVG text where possible. Figures in Roboto Mono, text IBM Plex Sans. Headlines Special Gothic 700, width 80 (90 under about 20px); headings outside the website may still be Plex Sans 700 at -0.02em. 5px corners, no pills.
- Tiles follow Britain Predicts: filled party colour, right-aligned heavy figures, label under a rule; text white or ink, whichever reads better (`BE.on`).
- Don't knows: voting intention uses headline figures (don't knows out); leader views, best party, PPM, EU and independence keep don't knows in. Never mix the two in one tracker.
- Like with like: a tracker only takes polls that offered the same choice (Preferred PM and best party are split by matchup).
- Open work lives in GitHub issues, so any conversation can pick it up. Link the issue in the PR.
