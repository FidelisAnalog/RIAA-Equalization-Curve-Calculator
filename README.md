# RIAA Equalization Curve Calculator

Plots the RIAA equalization curve for recording or playback, computed from its three time constants (3180, 318 and 75 µs). The curve can be shown whole or split into its turnover and shelf parts, each drawn against the full curve.

Below the plot is a table of values from 10 Hz to 50 kHz, which can be downloaded as CSV.

It runs on myhi.fi at <https://myhi.fi/tools/riaa-eq>, where it is titled "RIAA EQ".

## What is in this repo

| File | What it is |
|---|---|
| `riaa-eq.js` | The tool: the calculations and the interface |
| `riaa-eq.css` | Its styles |
| `.github/workflows/publish.yml` | Publishes the files above to the site |
| `LICENSE` | The licence |

There is no build step and nothing to install. The files here are the files the site serves.

## How the tool is loaded

This repo has no page of its own. The site's page loads, in this order:

1. `riaa-eq.css`
2. React 18.3.1 and ReactDOM 18.3.1 from cdnjs, then Plotly 2.35.2 from cdn.plot.ly
3. `riaa-eq.js`

The script draws the tool inside the element with the id `riaa-eq`. The page also loads the IBM Plex Sans and IBM Plex Mono fonts from Google Fonts.

That page is `tools/riaa-eq.md` in `FidelisAnalog/Documentation`. It belongs to the site's repository, not to this one.

## How this repo publishes to myhi.fi

Nothing is copied by hand. Every push to `main` runs `.github/workflows/publish.yml`, which opens a pull request in the site's repository (`FidelisAnalog/Documentation`) containing `riaa-eq.js` and `riaa-eq.css`, if they differ from what the site has. Merging that pull request puts the change live at `https://myhi.fi/tools/riaa-eq`.

The site's copies of these files are generated from this repo. Edit them here, not there.

## History

The tool was written inside the site's repository and moved here on 2026-12-11 with its commit history. Its first commit is dated 2026-04-01.

## Licences

- **This project:** Common Public Attribution License 1.0. Copyright (c) 2026 John P. Jones III. See [LICENSE](LICENSE).
- **React and Plotly:** loaded by the page from public CDNs and not included in this repo. Both are under the MIT licence.
