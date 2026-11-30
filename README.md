# PSDP Pulse: source code

Executive dashboard on Balochistan's Public Sector Development Programme (PSDP), Planning & Development Department, Government of Balochistan.
This package is the code and data as published on 29 November 2026.

## What is in it

```
dashboard/
  local-preview.html   runs the whole dashboard on your computer (see below)
  summary.html         Overview (PSDP 2026-27 summary), the design version
  projects.html        All projects: every scheme per book, progress, stalled and problematic lists
  insights.html        Insights: allocation and scheme trends, why the throw-forward rises
  app.html             the design shell (sidebar) around the dashboard pages, e.g. app.html#dcc
  pagegen/             builds projects.html and insights.html (python3 pagegen/make_pages.py part_projects.py part_insights.py)
  src/                 the pages, scripts and styles
    index.html         the page as published (all pages, sidebar, dialogs)
    calcs.js           filters and calculations on the scheme register (one place for every figure)
    ui.js              page switching, filter bar, tooltips, shared helpers
    views.js           Balochistan pages: overview, problem schemes, repeats, age, legacy, causes, districts, recovery, scheme profile
    prov.js, pvviews.js  Balochistan vs the other provinces
    iq.js              map, briefing mode, Ctrl+K search, built-in assistant
    dcc.js, dcc2.js, dcc3.js   Development Command Center (data and panels / map / right panel, dock and controls)
    style.css, prov.css, theme.css, iq.css, pmts.css, dcc.css   styles (pmts.css = PMTS look, dcc.css = Command Center)
    params.json        the page settings and their defaults (filters, selected district, map mode and so on)
    d3.min.js          the D3 charting library (ISC licence), used by every chart and map
    tabs.js, tabs.css  every table shown as a Tabulator grid (sorting, paging, resizable columns); Tabulator 6.3.1 is in tabulator.min.js
  data/
    register.json      11,566 schemes from the PSDP books 2024-25, 2025-26 and 2026-27, matched by Project ID
    dups.json          possible duplicate and overlapping scheme pairs
    books.json         book-level totals
    pvmetrics.json     four-province indicators with status (Verified, Reported, Calculated) and source
    pvschemes.json     four-province scheme lists, 2026-27
    pvtrend.json       province trend figures
    districts.json     approximate district headquarters and divisions (for the schematic map)
    pkmap.json         province outlines for the Pakistan map
    dcpop.json         PBS Census 2023, Table 1: district population and area
mirror/
  index.html           the PMTS-style mirror page with the Claude assistant
  schemes.json, summary.json   its data
```

## How to run it

Each part needs a small local web server, because the pages load their data files by address.

**Dashboard**
1. Open a terminal in the `dashboard` folder.
2. Run `python3 -m http.server 8000`.
3. Open http://localhost:8000/local-preview.html in a browser.

`local-preview.html` holds a small stand-in for the Claude artifact runtime (`dash`: data sources, `dash.calc`, `dash.draw`, `dash.params`), so all the pages work offline.
Settings are kept in memory only, so they reset when the page reloads.

**Mirror**
1. Run the same command in the `mirror` folder.
2. Open http://localhost:8000/index.html.

All tables and charts work. The AI assistant only answers inside claude.ai: anywhere else it says live answers are not available.

## How the code is organised

- **One writer.** Scripts compute figures in `dash.calc` (in `calcs.js`) and draw them in `dash.draw('name', fn)` functions tied to elements marked `data-draw='name'`. Changing a setting (`dash.setParams`) redraws what depends on it. Code outside a drawing only listens to clicks and sets classes, styles and values.
- **Filters are shared.** Book, division, district, sector, status, risk and cost size live in `params.json` and apply on every page, the Command Center included.
- **Units.** Scheme amounts are PKR million in the data. Pages show PKR billion where marked.
- **Sources.** Every province figure carries its status and source in `pvmetrics.json`. Risk classes show where to verify; they are not findings of failure. "Likely completed" means a scheme left the books fully funded, not that it was verified on site.

## Known limits

- District boundaries are not included: the map places district figures at approximate headquarters. Adding verified boundaries (for example the OCHA district file) would allow district shading.
- The PSDP books give no scheme coordinates and no tehsil, so neither is mapped.
- The live dashboard runs inside Claude's artifact viewer. To host it elsewhere, replace the stand-in `dash` runtime in `local-preview.html` with your own data loading and keep the same `dash.calc` / `dash.draw` calls.

## Licence

Code and data handling written for P&D Balochistan. Scheme data: Balochistan PSDP books. Census: Pakistan Bureau of Statistics. D3: ISC licence, Mike Bostock. Tabulator: MIT licence, Oli Folkerd.
