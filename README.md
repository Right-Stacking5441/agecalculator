# agecalculator.com (live)

Published from this repository's root on GitHub Pages. Do not push to `main` without HC CEO's go-live OK.

## /born-in/ year pages and the January rebuild

`/born-in/YEAR/` pages (1960 through the current year at build time) answer "born in YEAR, how old am I now". Static titles, H1s and answers are computed from the build date. Client JavaScript also recomputes them from the visitor's date, so a page stays right after a year rollover even before a rebuild.

The build scripts and the scheduled rebuild live in the preview/source repo, `Right-Stacking5441/agecalculator-preview`. A GitHub Action there runs at 00:05 UTC on 1 January (`python3 scripts/born_in.py`) and commits the result on the preview repo only. It must not push this live `main` branch.

To update production after that January rebuild (or after any later born-in fix): promote only the rebuilt `/born-in/` pages, the `/past/YEAR/` cross-link line if a new year was added, `sitemap.xml`, and any required `app.js` / `dates.js` changes. Do not copy other preview differences (preview banner, noindex, or unrelated page edits). Wait for HC CEO's OK before pushing `main`.

## SEO markup, share images and IndexNow

Titles, JSON-LD, `/og/` share images and the image entries in `sitemap.xml` are produced by `scripts/seo_schema.py` in the preview/source repo (`agecalculator-preview`), and applied to this tree with `python3 scripts/seo_schema.py --docs <this repo>`. `.github/workflows/indexnow.yml` pings IndexNow for changed pages after each Pages build; the key file is the public `*.txt` at the repo root.
