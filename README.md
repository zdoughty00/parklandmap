# Parkland Vacant Sites Map

An interactive map of Parkland's vacant land, buildings and lease spaces across Ontario, styled for Cushman & Wakefield Waterloo Region.

- Each site has a numbered pin labelled with its street address.
- Click a pin or a list item to see the listing name, address and property size.
- The site card shows an interactive **Google Street View** to the right of the property details. You can look around and move along the street there; **Open Street View full screen** opens the same view in a new tab. On phones, Street View sits under the details.
- **Google Maps** in the site card opens the location in Google Maps.
- You can search by address, city or listing, and filter by Land, Land & building, or For lease.

## Files

| File | What it is |
|---|---|
| `index.html` | The page: layout, styling and map logic |
| `sites.js` | The site data (one row per listing). Edit it to add, remove or move a site |
| `cw-waterloo-logo.png` | Cushman & Wakefield Waterloo Region logo |

The map library (Leaflet 1.9.4, open source) loads from unpkg.com, the street map comes from OpenStreetMap and the satellite imagery from Esri. Neither needs an API key.

## Publish with GitHub Pages

1. Push these files to the root of the repository's `main` branch.
2. On GitHub, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*. Then choose branch `main` and folder `/ (root)`, and click **Save**.
4. After a minute or two, the site will be live at `https://zdoughty00.github.io/parklandmap/`.

## Street View setup (optional)

Street View uses Google's standard keyless embed, so it works without any setup. If Google ever asks for a key, create a free **Maps Embed API** key in Google Cloud Console and restrict it to your site's address. Then paste it into `GOOGLE_EMBED_KEY` near the bottom of `index.html`.

## Editing a site

Each row in `sites.js` looks like this:

```js
{"listing": "Vacant Land", "street": "205 Weber St N", "city": "Waterloo, ON N2J 3H5", "acres": 0.564, "lat": 43.47608, "lng": -80.5185599}
```

To move a pin, right-click the right spot in Google Maps. The first line of the menu shows its coordinates: click it to copy them, then paste the two numbers into `lat` and `lng`.

Add `"approx": true, "note": "..."` to a row to give it a hollow pin and a "check location" note. Listings that share the same street and city are shown as one pin.

Coordinates were taken from Google Maps for each address in December 2026. Two sites are marked approximate: Farrans Point Road in Ingleside has no street number, and the Melancthon site is listed as an intersection.
