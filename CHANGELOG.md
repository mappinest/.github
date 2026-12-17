# Changelog

This release history is also available in the [web changelog](https://www.mappinest.com/docs/reference/changelog).

## 2026-12-08

- Added `lang` to [StyleJSON URLs](https://www.mappinest.com/docs/maps-api/stylejson#choose-a-label-language) so you can choose the label language for each map.

## 2026-12-06

- Added `attribution=false` to [TileJSON](https://www.mappinest.com/docs/tiles-api/tilejson#tilejson-attribution) for uploaded tilesets. When your Mappinest basemap already shows the credit, this option removes the duplicate from the tileset and keeps credits from other sources.

## 2026-11-26

- Added Google sign-in for account creation and login. Existing accounts with a confirmed Gmail address can connect Google in [Account → Security](https://www.mappinest.com/console/account#security) and keep using their password to log in.

## 2026-11-11

- Added [CSV point imports](https://www.mappinest.com/docs/dataset-api/upload#csv-point-imports) in the console, so coordinate tables can be uploaded and edited as GeoJSON datasets.

## 2026-11-02

- Added [GeoTIFF uploads](https://www.mappinest.com/docs/tiles-api/host-geotiff) with background raster preparation, so you can turn georeferenced imagery into map tiles without preparing a tile archive yourself.

## 2026-10-13

- Standardized [Tiles API](https://www.mappinest.com/docs/tiles-api) and [Maps API](https://www.mappinest.com/docs/maps-api) errors as JSON with `error.code` and `error.message`, including `401` for missing API keys, to simplify troubleshooting.

## 2026-09-08

- Added the [Dataset API](https://www.mappinest.com/docs/dataset-api) with GeoJSON/JSON upload, Studio editing, authenticated revision delivery, pagination, server mutations, and usage tracking.

## 2026-08-26

- Increased Free plan hosted storage from 1 GB to 5 GB while keeping the 1 GB per-file upload limit and allowance of 10 files.

## 2026-08-25

- Renamed the Map Styles API to the [Maps API](https://www.mappinest.com/docs/maps-api) and made `/v1/maps/{mapId}/style.json` the canonical StyleJSON endpoint. Retired `/styles` paths now return `410 Gone` with the corresponding Maps API replacement URL.

## 2026-08-06

- Added a public [status page](https://status.mappinest.com) with uptime history for the website, Studio/Console, Raster and Vector Tiles APIs, and Maps API.

## 2026-06-26

- Updated Leaflet vector tileset example dependencies to avoid deprecated vector-tile install warnings in local docs builds.

## 2026-06-23

- Added [Platform Limits](https://www.mappinest.com/docs/reference/limits) as the central reference for storage, upload, tile complexity, monthly usage.
- Added this changelog page to keep public API, docs, and examples changes in one place.
- Clarified that `GeoJSON` and `Shapefile` uploads are planned and not available in the current upload flow.

## 2026-05-14

- Documented tile complexity limits across Upload Data, Vector Tiles API, Raster Tiles API, and TileJSON pages.

## 2026-05-10

- Added tile complexity validation for uploads, including largest tile size, average tile size, raster resolution, vector layer count, and vector fields per layer.
- Added validation reports and plan-aware rejection behavior for heavy tilesets.

## 2026-05-07

- Introduced versioned API paths for Tiles API and what is now the Maps API.
- Added versioned `/v1/tiles/...` and `/v1/styles/...` URL patterns across API documentation and examples.
- Kept compatibility routing for existing unversioned tile and style paths.
