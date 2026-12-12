# Common Catalog

A searchable catalog of the satellite imagery Common Space has tasked from Satellogic for humanitarian work: filter by place, date and cloud cover, then open any image full screen at full resolution.

The page reads the live STAC catalog from Common Space's cloud storage, so new uploads appear here without changing this repository. Images are grouped by month of capture; in line with Common Space governance, the catalog doesn't say who requested an image.

- `index.html`: the page
- `countries.json`: country outlines (Natural Earth, public domain, via world-atlas)
- `d3-array.min.js`, `d3-geo.min.js`: d3 (ISC license)
- `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`: CMYK stripes icon

Imagery: Satellogic. Full-resolution imagery is licensed to Common Space; contact us before reusing it.

## How it works (cloud-native, no servers)
Following the Portolan approach, everything is files in a bucket:
- **STAC** catalog JSON plus a **stac-geoparquet** `items.parquet` per collection (query it with DuckDB)
- **Cloud-Optimized GeoTIFFs** (web mercator, JPEG + mask) streamed into **MapLibre GL JS** with HTTP range requests via `maplibre-cog-protocol`
- **OpenFreeMap** basemap (OpenMapTiles, OpenStreetMap)
- `AGENTS.md` next to the catalog tells AI tools how to use the catalog
