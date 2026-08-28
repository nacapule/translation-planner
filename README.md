# Translation planner

Answers one operational question about [prommer.net](https://prommer.net): at a
given translation pace, when does each language reach parity with the English
inventory?

Live: https://nacapule.github.io/translation-planner/

## How the numbers are computed

- `scripts/fetch_inventory.py` fetches `https://prommer.net/sitemap.xml`,
  follows it to the URL set, and counts URLs per language path prefix
  (`/de/`, `/es/`, ...). It writes `data.js`, which the page reads. The script
  asserts that per-language counts sum to the URL total. Committed snapshot:
  2026-08-28, 1,986 URLs, English at 760.
- Missing pages per language = English count minus that language's count. The
  page turns the gap into weeks and calendar dates under two allocation
  strategies: finish one language at a time (highest coverage first), or split
  the weekly pace evenly across all selected languages, reallocating capacity
  as each finishes.
- The sitemap carries no `lastmod` values, so the site's actual pace cannot be
  measured from public data. Pace is therefore an input with scenario presets
  (10–100 pages/week), and the page says so.

## Limitations

- One sitemap URL is treated as one page of translation work; real effort per
  page varies.
- Counting URLs assumes each English page is meant to exist in each selected
  language. The long-tail languages (Dutch through Norwegian) look
  intentionally partial in scope, so they are excluded from the default
  selection but can be toggled in.

## Run locally

Open `index.html` in a browser. Refresh the snapshot with
`python3 scripts/fetch_inventory.py` (stdlib only, no dependencies).
