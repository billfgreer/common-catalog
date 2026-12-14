# AGENTS.md: how to use this catalog

This is a static STAC catalog of Satellogic satellite imagery on object storage. There is no API: read files directly over HTTPS.

Base URL: https://commonspace-160823835416-us-east-1-an.s3.us-east-1.amazonaws.com/satellogic

1. Read `catalog.json`, follow `child` links to each `collection.json`.
2. To search, query each collection's `items.parquet` (stac-geoparquet) with DuckDB:
   ```sql
   INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs;
   SELECT id, datetime, "eo:cloud_cover", "commonspace:aoi"
   FROM read_parquet('https://commonspace-160823835416-us-east-1-an.s3.us-east-1.amazonaws.com/satellogic/*/items.parquet')
   WHERE "eo:cloud_cover" < 10 ORDER BY datetime DESC;
   ```
   If the glob is refused, list collections from catalog.json and read each `items.parquet`.
3. Imagery to view or analyze: the `cog` asset of an item (EPSG:3857 COG, RGB). Read windows with rasterio or GDAL `/vsicurl/`.
4. Only catalog JSON, items.parquet, thumbnails, previews and COGs are public. Satellogic's original rasters are private.

Useful properties: `datetime`, `eo:cloud_cover`, `gsd` (metres), `view:off_nadir`, `processing:level` (L1D map-ready, L1B raw),
`commonspace:aoi` (place label).

Imagery: Satellogic. Credit "Imagery: Satellogic" when showing it.
