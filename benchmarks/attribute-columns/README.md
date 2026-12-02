# attribute acceptance test

These scripts measure what attributes cost a map. An attribute
(`write(..., attributes=[...])`) is stored as a typed Parquet column per LOD
and fetched only when a style uses it. The scripts build three variants from
one source with one thinning recipe, measure them against each other and
against PMTiles, and print pass or fail against the thresholds at the top of
`verdict.mjs`.

| Variant   | Writer options                                                                                                                                                                                                            |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `columns` | `attributes=ATTRIBUTES`                                                                                                                                                                                                   |
| `auto`    | the writer's default, `attributes='auto'`: every number and boolean column except an integer column whose distinct values exceed half its values, such as an id, and every string column with at most 256 distinct values |
| `none`    | `attributes=()`: no attributes, the geometry-only reference                                                                                                                                                               |

For Japan, `ATTRIBUTES` is `height,class`, and the attribute only `auto`
keeps is `subtype`. The integer rule is `AUTO_ID_SHARE` in
`python/tiled_geoparquet/writer.py`. `build-variants.py --explicit-auto`
passes `auto` as a list from its own `cheap_columns` instead, which keeps
every integer column, ids included, so on a source with a mostly distinct
integer column the two `auto` builds differ.

## scripts

| Script              | Inputs and flags                                                                                                                                              | Output                                                                                                                                                                                 |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `derive-source.py`  | `FILE OUT [--check ORIGINAL]`; `FILE` is a local path, or an http(s) URL read one row group at a time                                                         | `OUT`, a source for the writer without the map columns and their `geo` metadata; `--check` compares it with an original source                                                         |
| `build-variants.py` | `SRC OUT_DIR --recipe denver\|japan [--attributes height,class] [--variants ...] [--repeat N] [--workers N] [--memory-limit LIMIT] [--explicit-auto]`         | `OUT_DIR/<variant>.parquet`, `<variant>.log`, and `builds.json` with build times (fastest of `--repeat`), writer options and compressed bytes per column group                         |
| `single-tiles.mjs`  | `--dir OUT_DIR [--pmtiles FILE_OR_URL] [--scenario japan\|denver\|PATH] [--named height] [--other subtype] [--latency 20]`; use `--latency 0` for remote URLs | `single-tiles.json`: requests, rounds, bytes and features of each named tile, variant and style, read `cold`, `next` and `warm`, and of PMTiles at the tile's zoom or its maximum zoom |
| `session.mjs`       | `--dir OUT_DIR [--pmtiles ...] [--scenario ...] [--latency 0,100] [--connections 0,6] [--repeat 3]`                                                           | `session.json`: requests, bytes, rounds and time per step and in total, for each latency and per-host connection limit (0 means none), from the run with the median total time         |
| `check-session.mjs` | `--file label=PATH --step N [--scenario ...] [--latency 100]`                                                                                                 | a printed check of one step, see [session check](#session-check)                                                                                                                       |
| `verdict.mjs`       | `--dir OUT_DIR [--scenario ...]`                                                                                                                              | pass or fail, printed, from whatever results are in the directory; the two measurement scripts print it too                                                                            |
| `lib.mjs`           |                                                                                                                                                               | shared code: the counting byte source, tile arithmetic, MVT feature counts and the common options                                                                                      |

The header comment of each script gives its full options and what it
measures. `scenarios/` holds the named tiles and routes for Japan and Denver;
`--scenario` also takes a path to a JSON file. The `japan` recipe is
`write-japan-tippecanoe.py`'s options in one `write` call, and the `denver`
recipe is `chain(drop_smallest(850_000), tiny_polygons())` with 8 workers.
The Node scripts import the built reader from `js/dist` and `pmtiles` from
`js/node_modules`, and serve a local file from disk behind a stand-in
`fetch`, so a path and a URL take the same reader code.

### thresholds

At the top of `verdict.mjs`. Every threshold is on read time: requests,
rounds and bytes. "Within x" means at most x heavier or slower, so a lighter
or faster result always passes.

- `auto` against `none`, geometry-only tiles, cold and next, every zoom: the
  same requests and rounds, bytes within 2%.
- `auto` against `columns`, tiles styled by the attribute both keep, cold
  and next, every zoom: the same requests and rounds, bytes within 2%.
- `auto`, tiles styled by the attribute both keep against geometry-only
  tiles, cold and next, every zoom: the same rounds.
- `auto`, the attribute only it keeps, warm: at most 2 rounds.
- Session at 100 ms per request, at every connection limit the session ran:
  `auto` no slower than `columns` in total, with every step reported.

File size and build time are reported but not checked. In the output of the
same-rounds check, `verdict.mjs` marks a zoom `(dense)` when `columns.log`
shows every row at it (the "rows shown at each zoom" line), or, without that
line, from the scenario's `dense_from`. No threshold depends on it.

## session model

`session.mjs` serves a Tiled GeoParquet file through the reader's own worker
module (`js/dist/worker.js`) with one CPU worker, so its readers, tile cache
and attribute handling are the map's own; it reads PMTiles with the
`pmtiles` package, as its MapLibre protocol does. On the map side:

- The tiles requested are those whose extent meets the viewport, at the view
  zoom rounded down and held to the source's zoom range, so past `maxzoom` the
  map overzooms. Tiles outside the source's bounds are skipped.
- MapLibre's tile cache per source is modelled at its default size, five
  viewports' worth of tiles. A style switch on a Tiled GeoParquet source
  changes its URL (`setUrl`, as `demo/compare.html` does), which empties that
  cache. On PMTiles a style switch only repaints the tiles already held.
- The added latency delays every request in the byte source, and the
  connection limit queues requests per host past N in flight.

Left out, any of which could move a close verdict:

- **CPU.** One thread decodes and encodes MVT, where the browser uses up to
  two helper workers, so these runs overstate CPU's share of elapsed time.
  MapLibre's parsing, layout and drawing are not counted for either format.
  The 0 ms runs show roughly how much of each total is CPU.
- **Animation and cancellation.** Each viewport is a jump (`jumpTo`), and each
  step waits for every tile. A pan or zoom animation requests tiles at
  intermediate views and cancels the ones it leaves behind, and MapLibre
  prefetches lower zooms during zoom animations.
- **Network.** Every request gets the same fixed delay, with no bandwidth
  limit, variation, TCP or TLS setup, or HTTP cache between visits. A
  per-host limit of 6 stands for HTTP/1.1; leave it at 0 for HTTP/2.
- **Placeholder tiles.** MapLibre draws parent or child tiles it already holds
  while loading. They change what the user sees and add no requests.

## session check

`check-session.mjs` runs one step alone on a fresh reader, then each of its
tiles alone in its own process, and checks that the step fetched exactly the
bytes the tiles need between them, plus coalescing gaps, with no byte fetched
twice, none missing, every request starting and ending on a wanted byte, and
the same features. It then runs the step at 0 ms and at `--latency` ms and
checks that the difference is within 25% of one latency per round.

## japan run

The Japan run needs a Linux VM with `uv` and Node 22. From a checkout of the
commit under test:

```sh
uv sync --locked
npm --prefix js ci
npm --prefix js run build
mkdir -p ~/attr-bench
HOSTED=https://carbonplan-share.s3.us-west-2.amazonaws.com/tiled-geoparquet/releases
uv run python benchmarks/attribute-columns/derive-source.py $HOSTED/5503c5a/japan_buildings.parquet ~/attr-bench/source.parquet
curl -fL -o ~/attr-bench/japan_buildings.pmtiles $HOSTED/6c3a4f9/japan_buildings.pmtiles
uv run python benchmarks/attribute-columns/build-variants.py ~/attr-bench/source.parquet ~/attr-bench --recipe japan --attributes height,class
node benchmarks/attribute-columns/single-tiles.mjs --dir ~/attr-bench --pmtiles ~/attr-bench/japan_buildings.pmtiles --scenario japan --named height --other subtype
node benchmarks/attribute-columns/session.mjs --dir ~/attr-bench --pmtiles ~/attr-bench/japan_buildings.pmtiles --scenario japan --named height --other subtype
node benchmarks/attribute-columns/check-session.mjs --file columns=$HOME/attr-bench/columns.parquet --scenario japan --named height --other subtype --step 5
node benchmarks/attribute-columns/verdict.mjs --dir ~/attr-bench --scenario japan
```

`derive-source.py` streams the 6.42 GB hosted file from S3, reads only its
source columns, about 4.3 GB, and holds one of its 52 row groups in memory at
a time; the derived source has the rows and columns of the hosted build's
source. The PMTiles archive (1.30 GB) is downloaded so that both formats are
read from the same disk with the same added latency; pointing `--pmtiles` at
the URL measures it over the real network instead.

- **CPU and memory.** 16 or more vCPUs and 64 GB. The Japan recipe runs 12
  workers with a 40 GB DuckDB limit: up to that limit in the main process,
  plus about 1 GB per worker. On a smaller machine `--workers` and
  `--memory-limit` override the recipe; build every variant with the same
  settings so that the build times compare.
- **Disk.** 150 GB free. About 4.5 GB for the source, 6 to 7 GB for each of
  `columns` and `none`, more for `auto`, where every LOD holds a column per
  kept attribute, and 1.3 GB for PMTiles: roughly 27 GB kept. A build needs
  free disk of about twice its output while it runs.
- **Time.** About 5 to 10 minutes to derive the source, depending on the link
  to S3. The Japan build takes 10 minutes on a 64 GB laptop, and the three
  builds about 10 minutes each; `auto` keeps 17 attributes, the count in the
  root of the hosted `5503c5a` file, and may take longer. Single tiles take a
  few minutes. The session runs 48 replays (4 files, 2 latencies, 2
  connection limits, 3 repeats), a few minutes for Denver and several times
  that for Japan. `--repeat 1` cuts it to a third.

## denver

The scripts also run on 1,753,860 Denver building footprints (id, height,
class). With no `subtype`, `columns` keeps only `height`, and `class` is the
attribute only `auto` keeps:

```sh
uv run python benchmarks/attribute-columns/build-variants.py denver.source.parquet BENCH --recipe denver --attributes height
node benchmarks/attribute-columns/single-tiles.mjs --dir BENCH --pmtiles denver.pmtiles --scenario denver --named height --other class
node benchmarks/attribute-columns/session.mjs --dir BENCH --pmtiles denver.pmtiles --scenario denver --named height --other class
```

The Denver PMTiles archive was made with tippecanoe 2.82 and the options of
the Japan archive (`-zg -Z 0 --drop-smallest-as-needed --extend-zooms-if-still-dropping`).
It was not calibrated against the thinning, so its feature counts are much
lower than the variants'.
