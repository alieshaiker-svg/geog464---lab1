# Montréal Playgrounds

Montréal Playgrounds is a web map for parents and caregivers exploring playgrounds around Montréal. It lets visitors filter playgrounds by borough, compare nearby tree-canopy information, open playground details, and save favourites.

**Live site:** [Montréal Playgrounds](https://alieshaiker-svg.github.io/geog464---lab1/A3_Yousif/site/)

## How to run and use the site

To run it locally, open the repository in VS Code, open `A3_Yousif/site/index.html` with Live Server, and visit the local address it provides. Serving the files is needed for the page to load the relative GeoJSON data files.

Basic flow: choose a borough, compare the Top 10 ranking, select a playground to locate its marker and open its popup, then save it to **My playgrounds** if you want to return to it.

## Final application features

- The map displays 918 playground features identified within mapped Montréal municipal public-space areas. This association does not confirm legal access or opening hours.
- The original 1,008 playground features are filtered to those with `access_class == "municipal_public_space"`. The playground/public-space name in `public_space_name` is the main visible name in the ranking, popups, and favourites.
- Users can filter by borough and see the count of playgrounds currently shown.
- A 2019 tree-canopy grid shows canopy percentage in 1 km squares. The darker green classes represent higher canopy coverage.
- The Top 10 ranking sorts playgrounds in the selected borough by `canopy_pct_250m`, the canopy percentage measured within 250 m of each playground. Playgrounds without numeric values are excluded; displayed percentages are rounded to one decimal place.
- Selecting a ranking item zooms to and highlights the matching marker, then opens its popup.
- The site has Home, Map, About, and Data and Sources pages. The map includes popups, overlay controls, a map guide, favourites, and a responsive layout.

The grid and ranking use different measurement scales: **the map grid is canopy coverage in each 1 km square; the playground ranking is canopy measured within 250 m of each playground.**

## What my map remembers

Readers can save playgrounds from their popups and revisit them in **My playgrounds**. Favourites are stored in the reader's own browser using `localStorage`; other users cannot see them. Each favourite is stored using the playground's unique `ID` and displayed using `public_space_name`. The saved list survives a page reload. A reader can remove a favourite by opening its popup and pressing **Saved (remove)**, or clear the site's data in their browser.

The feature is implemented by `site/remember.js` and connected to the map with the playground `ID` and `public_space_name`. It is browser-specific and does not sync between devices.

## Data processing

### Playground selection and public-space matching

`notebooks/A2_pipeline.ipynb` reads `data/terrain_sport_ext.json`, a GeoJSON FeatureCollection with 3,476 features. It keeps the 1,008 features whose `TYPE` is exactly `Aire de jeu - enfant`, validates them, and writes `data/playgrounds.geojson`.

`process_public_access.py` joins those playgrounds, after canopy values have been added, to the public-space polygons in `data/espace_vert.json`. It matches `INDEX_PARC` to `NUM_INDEX`, uses a within-polygon spatial match to resolve conflicting duplicate IDs, and adds fields including `public_space_name` and `access_class`. The script assigns `municipal_public_space` when the source `PROPRIETE` value is `Ville de Montréal`. It retains all 1,008 input playgrounds in `data/playgrounds_public_access.geojson`; `site/app.js` displays the 918 features in the municipal class. This classification is based on the mapped property association and does not establish access conditions.

### Lab 5 canopy method

`notebooks/lab5_canopy_analysis.ipynb` measures canopy around each playground using 250 m circular buffers and the Ville de Montréal Canopée 2019 polygons. The source coordinates and metadata identify EPSG:2950, which is used for area calculations. Ten invalid canopy geometries were repaired in memory; the source file was not modified. Overlapping canopy polygons are combined to avoid double-counting. The canopy area within each buffer is divided by the buffer area to calculate `canopy_pct_250m`. The enriched playgrounds are exported to `data/playgrounds_canopy.geojson` in EPSG:4326.

The notebook also creates 1 km × 1 km canopy grid cells over a snapped rectangular extent of the playground bounds. For each cell it measures the union of canopy polygon intersections and calculates canopy area divided by cell area. The GeoJSON output, `data/canopy_grid.geojson`, contains 1,122 cells, with canopy coverage from 0% to 79.47%. The grid is not clipped to the City of Montréal boundary; cells may extend beyond the city because the grid is generated over a rectangular analysis extent.

## Data sources and licences

### Playground locations

- **Dataset:** Installations récréatives, sportives et culturelles extérieures
- **Publisher:** Ville de Montréal
- **Source:** [Données Québec dataset](https://www.donneesquebec.ca/recherche/dataset/vmtl-installations-recreatives-sportives-et-culturelles/resource/1c239e86-8b36-476c-bd51-91a3cd20f687)
- **Date accessed:** September 29, 2026
- **Licence:** CC BY 4.0
- **Local source file:** `data/terrain_sport_ext.json`

### Tree canopy

- **Dataset:** Canopée (2019)
- **Publisher:** Ville de Montréal
- **Source:** [Données Québec Canopée dataset](https://www.donneesquebec.ca/recherche/dataset/vmtl-canopee)
- **Date accessed:** October 23, 2026
- **Licence:** CC BY 4.0
- **Raw source file:** `canopee-2019.geojson` was used by the canopy-analysis notebook but is not included in the current project folder. It can be obtained from the [Ville de Montréal Canopée open-data source](https://www.donneesquebec.ca/recherche/dataset/vmtl-canopee); the processed GeoJSON outputs used by the live site are included in `data/`.

### Public-space polygons used for filtering

- **Dataset:** Grands parcs, parcs d'arrondissements et espaces publics
- **Publisher:** Ville de Montréal
- **Source:** [Données Québec dataset](https://www.donneesquebec.ca/recherche/dataset/vmtl-grands-parcs-parcs-d-arrondissements-et-espaces-publics)
- **Licence:** CC BY 4.0
- **Local file:** `data/espace_vert.json` (internal layer name: `espvert.esv_espace_vert_vue_datefin_null`)
- **Use:** Match playground records to mapped public-space polygons and assign the `access_class` used by the website filter.
- **Date accessed:** TODO — add the access date if known.

The map uses Leaflet 1.9.4, loaded from the unpkg CDN, and OpenStreetMap tiles with attribution to © OpenStreetMap contributors.

## Design decisions

- I changed the site from a single map page to Home, Map, About, and Data and Sources pages.
- I use `public_space_name` for the main playground label instead of relying on technical IDs.
- After usability testing, I made ranking entries interactive so visitors can connect a ranked playground to its map marker.
- The map guide and layer descriptions explain the 1 km canopy grid separately from the 250 m playground ranking.
- I tested the responsive layout at phone sizes, including 390 px, and checked the map controls and ranking on mobile.

## Development and usability testing

### A3 ranking implementation

The ranking is implemented in `site/app.js`. It reads and validates `canopy_pct_250m`, excludes non-numeric values, sorts the remaining playgrounds from highest to lowest coverage, and displays at most ten for the selected borough. Changing the borough updates both the map count and ranking. Selecting a ranked item finds the feature by its ID, highlights its marker, moves the map, and opens the popup. The popup also shows the matching playground ID.

### Lab 6 ranking tests

1. **Ranking for a borough:** Select Saint-Laurent. Expected: no more than ten entries, ordered by `canopy_pct_250m`, with percentages to one decimal place.
2. **Ranking updates:** Change from Saint-Laurent to another borough. Expected: the count and ranking use only the newly selected borough.
3. **Missing canopy data:** A playground has a null, missing, or non-numeric `canopy_pct_250m`. Expected: it is excluded without breaking the map or remaining ranking.

**Results (November 3, 2026):**

- Saint-Laurent showed a descending Top 10 beginning at 42.5%.
- Changing to Anjou updated the count and showed only Anjou playgrounds in descending order.
- Test data with missing, null, and non-numeric canopy values was excluded without a JavaScript error.

### Lab 7 pre-flight checks

These are the recorded checks from the A3 version; they are not a new accessibility audit of the final A4 pages.

| Check | Result | What I did |
| --- | --- | --- |
| Cold start | PASS | Opened the live site in a private window and refreshed. The map loaded without console faults. |
| Read every label | PASS | Checked the header, ranking panel, legend, popups, and visible text for `undefined`, `null`, `NaN`, or `[object Object]`. |
| Ask twice | PASS | Changed the selected borough more than once and checked the count and ranking. |
| The edge | PASS | Tested an edge case and checked that the page did not leave an incorrect old result or produce an error. |
| The data does not come | PASS | Blocked a GeoJSON request, refreshed, then unblocked it and refreshed again; the data loaded normally. |
| On a phone | PASS — fixed | Fixed clipping in the header, controls, and ranking panel, then retested at phone size and on a phone. |
| Mouse in my pocket | PASS | Used Tab, Enter, and Space to check keyboard access to page controls. |
| Accessibility audit | PASS — issue noted | A mobile Lighthouse audit of that version scored 98/100 and reported “Document does not have a main landmark.” The final pages now use a `<main>` landmark; this historical score was not rerun for A4. |

### Part 3 usability test: connecting the ranking to the map

**Evidence:** One tester clicked ranked playgrounds but nothing happened. Another focused on the greener grid squares instead of connecting a Top 10 entry to a particular map marker.

**Change:** I made each ranking item interactive. Selecting one moves to and highlights its matching marker and opens its popup with the matching playground ID.

**Recheck:** A new tester selected the highest-ranked playground and identified its marker without help. The fix worked.

- **Before:** `screenshots/before.png`
- **After:** `screenshots/after.png`

## How the website works

Python notebooks prepare the original playground data and canopy analysis. GeoPandas and related geometry tools are used for spatial matching, buffers, area calculations, and the public-space processing script. The processed layers are exported as GeoJSON.

The site loads the playground and canopy GeoJSON files and displays them with Leaflet. JavaScript handles borough filtering, counts, ranking, marker and popup interactions, layer controls, and the map guide. `remember.js` stores and restores favourites in the browser's `localStorage`.

## Project layout

```text
A3_Yousif/
├── data/
│   ├── canopy_grid.geojson
│   ├── espace_vert.json
│   ├── playground_grid.geojson
│   ├── playgrounds.geojson
│   ├── playgrounds_canopy.geojson
│   ├── playgrounds_public_access.geojson
│   └── terrain_sport_ext.json
├── notebooks/
│   ├── A2_pipeline.ipynb
│   ├── lab5_canopy_analysis.ipynb
│   └── lab5_playground_grid.ipynb
├── process_public_access.py
├── screenshots/
│   ├── after.png
│   ├── before.png
│   └── QR.png
├── site/
│   ├── about.html
│   ├── app.js
│   ├── data.html
│   ├── index.html
│   ├── map.html
│   ├── remember.js
│   └── style.css
└── README.md
```

## Limitations

- A playground's association with a mapped municipal public-space polygon does not guarantee legal access or opening hours.
- Canopée data represents 2019 conditions; it is not a real-time shade estimate.
- The 1 km grid is generated over a rectangular analysis extent and is not clipped to the City of Montréal boundary, so some cells may extend beyond it.
- Favourites are stored only in the reader's browser and do not sync between devices.
- The basemap and externally hosted Leaflet files require an internet connection.
- The site has borough filtering but no free-text playground search or category filter.

## AI disclosure

I used GitHub Copilot in VS Code through GitHub Education in the Bring your own agent / Blue lane. I did not record the specific model.

Copilot helped me with technical implementation and writing across the project, including the A3 canopy ranking and ranking-to-marker interaction; the Lab 9 `remember.js` favourites integration; keeping favourites tied to playground IDs and visible names while the displayed playground layer is rebuilt for borough filtering; integrating `public_space_name` and the final public-space classification; the Home / Map / About / Data and Sources structure and visual styling; the map guide and layer controls; responsive and phone checks; and organizing and editing this README.

An early ranking approach introduced a heat-exposure proxy and a combined environmental suitability score. That did not fit my project, so I rejected it and kept the ranking based on the existing `canopy_pct_250m` field. I reviewed Copilot suggestions, changed approaches that did not fit, and tested the resulting features. The project purpose, intended audience, choice to compare canopy only, test cases, design decisions, and verification remained mine. I checked the borough filter, counts, ranking, popups, ranking-to-marker interaction, favourites, canopy layer, and responsive layout.