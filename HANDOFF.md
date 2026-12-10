# Handoff: Parkland Vacant Sites map

This is a static map site for Cushman & Wakefield Waterloo Region, showing 40 Parkland listings at 38 Ontario locations. It is meant to be hosted on GitHub Pages at `https://github.com/zdoughty00/parklandmap`.

## Current state

- `index.html`: the page. It uses Leaflet 1.9.4 from unpkg (with SRI hashes), an OpenStreetMap street basemap and Esri satellite imagery, neither of which needs an API key. It shows numbered pins labelled by street address, a sidebar with search and type filters, and popups with listing, acreage and type. Each popup is a wide card: header across the top, details on the left and a live Google Street View iframe on the right (stacked on phones). The iframe exists only while the popup is open.
- `sites.js`: `window.SITES = [...]`, one object per listing: `listing, street, city, acres, lat, lng`, plus optional `approx` and `note`. Listings that share the same street and city are grouped into one pin.
- `cw-waterloo-logo.png`: the logo supplied by the user, with a transparent background.
- `.nojekyll`: tells GitHub Pages to serve the files as-is.
- `data/`: source spreadsheets (original and cleaned) and `google-geocodes.json`, the coordinates keyed by cleaned address. This folder is not used by the page.

## Brand

The colours and type follow the C&W Visual Identity Guidelines v3.0 (06.2024):
- Indigo `#1D1740` is the primary colour.
- Blue `#0093AD` is the accent and marks the selected site.
- Grey `#545859` is used for secondary text.
- Approved tints only. There are no tints of Indigo or Red, and red appears only in the logo.
- Type is Arial, the approved substitute for Gotham.

## How the coordinates were made

Each address was searched in Google Maps, and the place pin's `!3d/!4d` coordinates were read from the resulting URL. An earlier attempt with Nominatim/Photon put several sites 3–5 km off, so don't regenerate the coordinates with OSM geocoders. Two sites are marked `approx: true`:
- Farrans Point Road, Ingleside: the listing has no street number.
- Hwy 10 & County Rd 17, Melancthon: the listing is an intersection.

## Street View

The iframe uses Google's keyless embed: `https://www.google.com/maps?layer=c&cbll=LAT,LNG&cbp=12,0,0,0,0&output=svembed`. This redirects to `/maps/embed?pb=...`, and it was confirmed to render inside an iframe in Chrome. If Google starts requiring a key, set `GOOGLE_EMBED_KEY` in `index.html` and the page switches to the official Maps Embed API (`/maps/embed/v1/streetview`).

## Known issues and to-dos

1. **Basemap.** CARTO tiles returned an "API key required" image, so the street map now uses OpenStreetMap's standard tiles (`tile.openstreetmap.org`, no key; the attribution must stay visible). Satellite stays on Esri World Imagery, which is keyless.
2. **GitHub repo.** `zdoughty00/parklandmap` is private and holds the page files on `main`. The `data/` spreadsheets are not in the repo; they aren't used by the page.
3. **GitHub Pages.** Pages needs the repo to be public on a free plan. Then set Settings → Pages → Deploy from branch `main`, folder `/ (root)`.
4. **Street View heading.** The view opens facing north (`cbp=12,0,...`). It could be aimed at the lot if the nearest pano position were known.
5. **Labels.** Permanent address labels appear only at zoom 9 and above to avoid overlap at the provincial view. The user asked for sites to be "labelled by address", so check whether they want labels visible at every zoom.

## Quick test

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```
Click a list item. The map should zoom to the site, and the popup should open with Street View to the right of the details. Then toggle Satellite.
