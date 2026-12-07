# tiled-geoparquet

[![CI](https://github.com/carbonplan/tiled-geoparquet/actions/workflows/ci.yml/badge.svg)](https://github.com/carbonplan/tiled-geoparquet/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

Tiled GeoParquet is one GeoParquet file for a zoomable map and the original
analytical data. This experimental layout keeps the original feature
geometries and source columns alongside compact, thinned overviews. A spatial
index lets a browser fetch the Parquet pages that a map tile needs without
opening the full footer. Ordinary GeoParquet tools query the original
columns; the map uses a custom reader. That reader also maps any WKB
GeoParquet without overviews straight from its rows, which suits files of a
few MB ([plain GeoParquet](js/README.md#plain-geoparquet)).

Format draft 0.2.0. The format can still change. The Python and JavaScript
packages take the format's version, so 0.2.x reads and writes format 0.2.

[Live comparison](https://tiled-geoparquet.pages.dev/) ·
[Format specification](spec/SPEC.md) ·
[Spatial index](spec/SPATIAL-INDEX.md) ·
[Writer guide](docs/usage.md) ·
[Reader guide](js/README.md) ·
[Comparison with other formats](docs/comparison.md) ·
[Contributing](CONTRIBUTING.md)

## demo

The [live comparison](https://tiled-geoparquet.pages.dev/) draws Tiled
GeoParquet and PMTiles built from the same Japan buildings side by side, with
optional panes for [COGP](https://github.com/Kanahiro/cloud-optimized-geoparquet)
(Cloud-Optimized GeoParquet) and Esri's Spatially Optimized Parquet. It opens over
Tokyo coloured by `class`, and its style menu lists the source's flat columns
except `id`, plus geometry only. Pan and zoom the maps together and compare
the request and byte counters, which the
[comparison](docs/comparison.md#the-hosted-page) explains. The code is in
[demo/](demo/README.md).

## background

A map archive makes display fast; an analytical table preserves the data needed
for queries and new styles. This project explores whether one file can do both
with competitive map access. The original geometry appears once, in the
source geometry column. Display geometry, a copy per zoom of the attribute
values that a map styles by, and copies of features that reach across a
tile's edge take extra space, but there is no separate archive of
pre-encoded MVT tiles. A map can style by any column without the file being
rebuilt ([write a file](#write-a-file) says how).

![Layout of a Tiled GeoParquet file: a table with source and overview columns, and the byte ranges a map reads for one tile](docs/layout.svg)

The figure draws the file as a table and as bytes. The row count and column
sizes are those of the Japan file in [measurements](#measurements); the
filled rows and segment widths are schematic. Its numbered steps are the
simplest read of an overview tile from a newly opened file: the root of
the spatial index in the first 16 KiB, read once per file; a directory leaf,
the index node that lists the byte ranges of pages, the tile's among them; and the
tile's pages in the overview columns. A style that uses an attribute also
reads that attribute's entry in the directory and its pages. Each step needs
the response to the one before it, so each is a round of requests. DuckDB and PyArrow open the file through its Parquet footer; the map
reads neither the footer nor Parquet's page indexes.

The intended use is a static dataset that people need to both explore and query.
If map delivery is the only requirement, PMTiles is the simpler choice. Several
other GeoParquet overview designs exist: COGP, Esri's Spatially Optimized
Parquet, tylertoo's overviews, GeoParquet with baked PMTiles, and the
GeoParquet LOD extension draft (PR 299). The
[comparison](docs/comparison.md#relation-to-other-proposals) describes how
this layout differs from each;
[prior work and attribution](THIRD_PARTY.md) lists what it builds on.

## data requirements

Input is GeoParquet with WKB geometry in longitude/latitude (OGC:CRS84 or
EPSG:4326 in x/y order), one geometry family per file. The overviews are
stored in Web Mercator metres.

Host the final file at an immutable URL with HTTP Range support and CORS. A
generic Parquet rewrite loses the spatial index; rebuild from the source
GeoParquet instead.

## install

Neither package is on a registry yet, so both install from a clone of this
repository. The writer needs Python 3.12+ and uv, and the reader Node 22+.

```sh
uv sync --locked
npm --prefix js ci
npm --prefix js run build
```

To use the reader in an app, install the built package by path
(`npm install ../tiled-geoparquet/js`). The `tiled-geoparquet/tiles` entry
starts a worker from `worker.js` beside it, which your bundler has to emit
([bundling](js/README.md#bundling)).

## usage

### write a file

Save the following as `build.py` in the repository root and run
`uv run python build.py`. Supply your own `buildings.parquet`. The first
build may download DuckDB's spatial extension.

```python
from tiled_geoparquet import chain, drop_smallest, tiny_polygons, write

if __name__ == '__main__':
    write(
        'buildings.parquet',
        'buildings.lod.parquet',
        thinning=chain(drop_smallest(850_000), tiny_polygons()),
    )
```

`write()` builds the overviews, tile-aligned pages, and the spatial index
in one call and replaces the output only after the build succeeds; allow
temporary disk space beside the output for its intermediate file. Its worker
processes import the script again, hence the `__main__` guard. The same
build from the CLI is
`tiled-geoparquet write buildings.parquet buildings.lod.parquet --thinning 'smallest:850000>tiny'`.
Without a thinning, both drop a fixed share of features at each coarser zoom
(`drop_rate(2.5)`; see [thinning](docs/usage.md#thinning)).

`drop_smallest(850_000)` drops each zoom's smallest shapes until the busiest
tile is estimated at 850,000 bytes or less. Tune such budgets to your data
against the [tile sizes](docs/usage.md#tile-sizes) that the build logs.

By default (`attributes='auto'`) the writer also keeps some source columns as
attributes: a column per zoom level, which a tile reads only when a style
names it, in the same rounds of requests as its geometry. A style can also
use any other column, which the reader looks up in the table's rows at more
cost. `auto` takes every flat number and boolean column, except integer
columns whose values are mostly distinct, such as ids, and every string
column with at most 256 distinct values. `attributes=['height']` keeps only
the columns it names, and `['auto', 'id']` keeps the default columns plus an
`id` column, which the default leaves out, for a map to join on
([Attributes](docs/usage.md#attributes)).

### query the file

The output still contains the original geometries and all source columns.
For example, with `class` and `height` columns in the source, query the same
file with DuckDB from `uv run python`:

```python
import duckdb

duckdb.sql("""
    SELECT class, count(*) AS buildings, avg(height) AS mean_height
    FROM read_parquet('buildings.lod.parquet')
    GROUP BY class
""").show()
```

The table has one row per source feature, so this counts the original
buildings.

The map reader has two more columns of its own: `lod` (level of detail),
the overview geometry as packed binary, and `lod_attributes`, the attribute
values for each zoom level, when the file keeps attributes.
`lod_attributes` has fields named like the source columns, but its values
are stored together at the start of each page, so `lod_attributes.height` on
a row is not that row's height. A query has no use for either column, so name the columns it needs, or drop
them with `SELECT * EXCLUDE (lod, lod_attributes)` in DuckDB (`EXCLUDE (lod)`
for a file without attributes) or a `columns=` list in PyArrow.

### view it locally

With the reader built, run:

```sh
npm --prefix js run demo:compare -- --lod /path/buildings.lod.parquet
```

This serves the comparison page on port 8094 and prints its address. The
page opens on the whole extent of the file and loads MapLibre from a CDN.
`--pmtiles` adds a pane for a PMTiles archive of the same data, and
[demo/README.md](demo/README.md) lists the other options. A tiny synthetic
fixture for checking installation is available in the
[contributor guide](CONTRIBUTING.md#development).

### add it to a map

In a MapLibre app, after creating the map and loading its style:

```js
import * as maplibregl from 'maplibre-gl'
import { registerProtocol, sourceUrl } from 'tiled-geoparquet/tiles'

const url = 'https://example.com/buildings.lod.parquet'
registerProtocol(maplibregl)
map.addSource('buildings', {
  type: 'vector',
  url: sourceUrl({ url, layer: 'buildings', properties: ['height'] }),
})
map.addLayer({
  id: 'buildings',
  type: 'fill',
  source: 'buildings',
  'source-layer': 'buildings',
})
```

MapLibre requests the source as it is added, which opens the file and gives
the source its bounds and zoom range. The map overzooms the finest overview
past its zoom, as it does a PMTiles archive; `sourceUrl(config, { maxzoom: 18 })`
draws exact source geometry from there to z18, at more bytes per tile
([reader guide](js/README.md#in-a-maplibre-app)).

The tiles are standard Mapbox Vector Tiles, so any map library that lets you
load a tile's bytes yourself can draw them with `fetchTile`
([OpenLayers](js/README.md#in-other-map-libraries)). Clients that only fetch
tile URLs, such as desktop GIS, read them from
[`tiled-geoparquet-serve`](js/README.md#serving-tiles-over-http). The reader
also returns whole features as batches with typed coordinate buffers, with
GeoJSON, GeoArrow IPC and MVT adapters; the
[deck.gl example](https://tiled-geoparquet.pages.dev/deck/) draws the hosted
Japan file with them.

## measurements

[The comparison](docs/comparison.md) reads single tiles of 53,742,978
Overture building footprints in Japan with five readers: this layout, COGP
2.2.2, Esri's Spatially Optimized Parquet with its reference reader,
GeoParquet with baked PMTiles with its reader, and PMTiles written by
tippecanoe. This layout and PMTiles open with one 16 KiB request; COGP and
Esri SOP read 1.50 and 2.62 MB of Parquet footer, and baked PMTiles 16.46 MB.
With the three attributes that the PMTiles tiles hold, this layout's tiles
read more bytes than PMTiles at z8 and no more from z11, in 5 to 8 requests
to PMTiles' 2. The files do not agree on what a tile should contain, so the
[full table](docs/comparison.md) gives feature counts beside the bytes.

To measure whole views, each of the four readers on the
[hosted page](https://tiled-geoparquet.pages.dev/), which has no pane for
baked PMTiles, was loaded alone at Tokyo zoom 11 and moved through seven
pans, zooms and jumps ([the path](docs/comparison.md#a-pan-and-zoom-path)).

|                       | Tiled GeoParquet | COGP 2.2.2                      | Esri SOP            | PMTiles          |
| --------------------- | ---------------- | ------------------------------- | ------------------- | ---------------- |
| First view, Tokyo z11 | 2.22 MB, 9 req   | 2.19 to 2.24 MB, 33 to 35 req   | 18.27 MB, 289 req   | 2.55 MB, 14 req  |
| Seven moves           | 7.58 MB, 36 req  | 7.55 to 7.74 MB, 372 to 388 req | 48.46 MB, 955 req   | 8.51 MB, 51 req  |
| Whole path            | 9.80 MB, 45 req  | 9.74 to 9.96 MB, 405 to 423 req | 66.73 MB, 1,244 req | 11.06 MB, 65 req |

The Tiled GeoParquet pane is coloured by `height`; shapes only, its path
reads 9.59 MB in 29 requests. The PMTiles tiles hold their three attributes
whichever one is shown, and the COGP and Esri panes draw shapes only. As
with single tiles, the panes do not draw the same buildings in a view. The
COGP pane's counts differed between runs, so its cells give the range over
four runs. [The comparison](docs/comparison.md) has definitions,
provenance, and reproduction steps.

These are reads of one dataset from one network; they show competitive
request counts and transfer sizes, not a general speed ranking.

## tradeoffs

- **Size and build.** The Japan file is 6.42 GB, against 4.84 GB for the
  analytical source and 1.30 GB for PMTiles, which provide different
  capabilities. The build is an offline step that an update repeats; on a
  64 GB laptop the Japan build takes 12 minutes
  ([build time and memory](docs/usage.md#build-time-and-memory)).
- **Custom encoding.** Ordinary tools read the source columns but cannot
  interpret the overview payloads, so an analysis leaves them out. There is
  one implementation of a draft spec and no independent conformance suite,
  and compatibility has been exercised with PyArrow and DuckDB, not every
  Parquet reader or rewriter ([design alternatives](docs/design-alternatives.md)).
- **Attribute requests.** A tile styled by an attribute takes one or two more
  requests, in the same rounds as its geometry. A source column that is not
  an attribute, such as an integer id or a nested field, takes one more round
  and, where thinning drops most rows, up to 5.8 times the bytes
  ([what attribute columns cost](docs/design-alternatives.md#what-attribute-columns-cost)).
- **HTTP cache.** Chrome's HTTP cache sends the range requests of one URL
  one at a time, so by default a tile's requests skip it and a view opened
  again reads from the network. The `rangeParam` option gives
  each range its own URL, so the requests go through the cache side by side
  ([requests](js/README.md#requests)).
- **Selective overviews.** Thinning and quantization serve display, not
  exact analysis, and whole-feature overview queries keep the thinning and use bbox overlap, not
  exact intersection. Use the original geometry for exact work. The thinning budgets of the Japan comparison were calibrated
  for that file ([the build](docs/comparison.md#the-tiled-geoparquet-build))
  and are not a general default.
- **Tile margins.** An overview tile copies a neighbouring feature only
  within the file's margin, 2 pixels by default (tippecanoe's buffer is 10),
  and MapLibre clips fill and line layers to each tile, so a line or outline
  wider than twice the margin can be cut along a tile edge. `margin_pixels`
  widens it at a cost in copies and bytes ([margins](docs/usage.md#margins)).
- **Browser work and memory.** Pages must be decoded and converted to MVT, with
  caches and a worker pool. Low-memory devices and prolonged sessions need more
  testing.
- **Coverage.** Performance work focuses on buildings; points and lines have
  correctness fixtures, but large overlapping polygons, antimeridian
  behaviour, unthinnable data, and broader CRS needs require further
  evaluation. Full [validation](docs/usage.md#validation) checks overview
  payloads, index consistency and that the finest overview shows every row,
  but does not prove polygon topology or source-data equality.

## contributing

Issues, questions and pull requests are welcome. The format is an
experimental draft, so feedback on the design is as useful as code, for
example a dataset where it does poorly or an idea for making the layout
simpler. [CONTRIBUTING.md](CONTRIBUTING.md) has setup and test instructions.

## thanks

This layout builds on other work on GeoParquet overviews and vector tiles.
[COGP](https://github.com/Kanahiro/cloud-optimized-geoparquet) and
[GeoParquet PR 305](https://github.com/opengeospatial/geoparquet/pull/305)
informed the quantized coordinate transform, and the reader uses
`@cogp/reader` and adapts its MVT, clipping and geometry-builder code. The
per-resolution geometry columns and page-index-based spatial access draw on
[GeoParquet PR 299](https://github.com/opengeospatial/geoparquet/pull/299)
and [Esri's Spatially Optimized Parquet](https://github.com/Esri/spatially-optimized-parquet).
[Tippecanoe](https://github.com/felt/tippecanoe) inspired the zoom
selection, feature dropping and tiny-polygon display.
[Prior work and attribution](THIRD_PARTY.md) has the details and the
dependencies. LLMs of several makes aided in the coding and debugging of this
library.

## license

All the code in this repository is
[MIT](https://choosealicense.com/licenses/mit/)-licensed, except the vendored
Esri comparison reader, which is Apache-2.0 and retains its license. We
request that you please provide attribution if reusing any of our digital
content (graphics, logo, articles, etc.). External datasets have their own
terms; see [THIRD_PARTY.md](THIRD_PARTY.md).

## about us

CarbonPlan is a nonprofit organization that uses data and science for climate
action. We aim to improve the transparency and scientific integrity of
climate solutions with open data and tools. Find out more at
[carbonplan.org](https://carbonplan.org/) or get in touch by
[opening an issue](https://github.com/carbonplan/tiled-geoparquet/issues/new)
or [sending us an email](mailto:hello@carbonplan.org).
