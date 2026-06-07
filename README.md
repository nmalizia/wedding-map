# wedding-map

A single-page interactive map built for Evan & Kait's wedding weekend in Canandaigua, NY. Displays venue, accommodation, and points of interest with always-visible labels, color-coded by category, and a responsive layout for mobile and desktop.

## Features

- **Color-coded pins** — Wedding locations (rose), Accommodations (sage), Points of Interest (gold)
- **Always-visible labels** with event context (e.g. "Rehearsal & Wedding") rendered directly on the map
- **Priority-based label collision detection** — lower-priority labels are nudged or hidden when space is tight, recalculated on every zoom and pan
- **Responsive layout** — sidebar on desktop, slide-out drawer on mobile
- **Tap-to-call** phone numbers in pin popups on mobile
- Hosted on GitHub Pages; no backend, no dependencies beyond Leaflet and Google Fonts

## Stack

- [Leaflet.js](https://leafletjs.com/) for map rendering
- [CartoDB Positron](https://carto.com/basemaps/) tile layer
- Vanilla HTML/CSS/JS — single self-contained file

## Deployment

The map is a single file (`index.html`) hosted via GitHub Pages. To deploy your own copy:

1. Fork or clone this repo
2. Enable GitHub Pages in Settings → Pages → Deploy from `main` branch, root directory
3. The map will be live at `https://<your-username>.github.io/wedding-map`

## Updating Locations

All location data is defined in the `locations` array near the top of `index.html`. Each entry follows this shape:

```js
{
  name: "The Fallbrook House",
  event: "Rehearsal & Wedding",   // null if not a wedding event
  phone: "(585) 394-4077",        // null if not applicable
  address: "1 Fallbrook Park",
  category: "wedding",            // "wedding" | "accommodation" | "poi"
  lat: 42.8711166,
  lng: -77.2570648
}
```

Categories control pin color and label priority in the collision resolver.
