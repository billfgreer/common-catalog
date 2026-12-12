# Common Catalog

A browsable catalog of the satellite imagery Common Space has tasked from Satellogic for humanitarian work: a world map, a thumbnail gallery and plain-language details for each image.

The page reads the live STAC catalog from Common Space's S3 storage
(`https://commonspace-160823835416-us-east-1-an.s3.us-east-1.amazonaws.com/satellogic/catalog.json`),
so new uploads appear here without changing this repository.

- `index.html`: the page
- `land.json`, `land50.json`, `countries.json`: coastlines and country outlines (Natural Earth, public domain, via world-atlas)
- `d3-array.min.js`, `d3-geo.min.js`: d3 (ISC license)

Imagery: Satellogic. Previews only; full-resolution originals are licensed to Common Space.
