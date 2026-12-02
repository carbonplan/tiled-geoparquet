# demo

This folder holds the comparison page (`compare.html`), the local server that
serves it with your files (`serve.mjs`), the script that builds the hosted
copy (`build-share.mjs`), a script that prints fixed colour scales for it
(`domains.py`), and a deck.gl example (`deck/`).

## local comparison

From the repository root, after `npm --prefix js ci`:

```sh
npm --prefix js run demo:compare -- --lod /path/indexed.parquet --pmtiles /path/baseline.pmtiles
```

`--lod` names a Tiled GeoParquet file, such as one written as the
[README](../README.md#write-a-file) shows; `lod` is the page's name for
this reader, and `build-share.mjs` below takes the same file as `--url`. The
command bundles the reader and serves `demo/compare.html` at
`http://127.0.0.1:8094`, opened on the whole extent of the file. `--center
lon,lat` and `--zoom` set another view, and `--port` another port.
`--pmtiles` is optional and adds a pane that reads a PMTiles archive of the
same data, and `--cogp` and `--esri` paths add the other readers. For
a scripted five-reader measurement, see
[the comparison](../docs/comparison.md#reproducing).

The page is the one hosted at <https://tiled-geoparquet.pages.dev/>, and
[the comparison](../docs/comparison.md#the-hosted-page) explains its
counters. Its query parameters:

- `url=`, `pmtiles=`, `cogp=` and `esri=` name the files of the panes, and
  `pmtiles_layer=` the archive's layer (`buildings` by default).
- `panes=lod,pmtiles,cogp,esri` chooses the panes; a pane left out requests
  nothing.
- `center=lon,lat` and `zoom=` set the starting view.
- `style=class` sets the style that the page opens with.
- `hide=id` leaves a column out of the style menu.
- `stops=name:0,10,40` sets the colour stops for a number.
- `cache=on` sends every reader's requests through the browser's cache.
- `basemap=1` adds a basemap.

A deck.gl example is hosted at <https://tiled-geoparquet.pages.dev/deck/> and
runs locally at `http://127.0.0.1:8094/demo/deck/index.html` after
`npm --prefix js run demo:compare`, where it opens the `--lod` file. It reads
each tile's features with `readFeatures`, converts them with
`batchToGeoArrow`, and draws them with the layers of
`@geoarrow/deck.gl-geoarrow`.

## the hosted page

The public comparison at <https://tiled-geoparquet.pages.dev/> is a static
build of `demo/` pointed at the hosted files
([Files](../docs/comparison.md#files)). Deploying it needs write access to the
Cloudflare Pages project, and uploading a file needs write access to the S3
bucket. From the repository root, bundle the reader and build a separate
static folder:

```sh
npm --prefix js run demo:bundle
node demo/build-share.mjs \
  --out /private/tmp/tiled-geoparquet-share \
  --url https://carbonplan-share.s3.us-west-2.amazonaws.com/tiled-geoparquet/releases/5503c5a/japan_buildings.parquet \
  --pmtiles https://carbonplan-share.s3.us-west-2.amazonaws.com/tiled-geoparquet/releases/6c3a4f9/japan_buildings.pmtiles \
  --cogp https://carbonplan-share.s3.us-west-2.amazonaws.com/tiled-geoparquet/releases/6c3a4f9/japan_buildings.cogp-2.2.2.parquet \
  --esri https://carbonplan-share.s3.us-west-2.amazonaws.com/tiled-geoparquet/releases/6c3a4f9/japan_buildings.sop.parquet \
  --release 5503c5a \
  --hide id \
  --style class \
  --domains demo/japan-domains.json
wrangler pages deploy /private/tmp/tiled-geoparquet-share \
  --project-name tiled-geoparquet --branch main
```

`--release` is the commit that the page's notes and its `release.json`
name. The `--domains` option takes a JSON file of fixed colour scales. The
page takes a column's colours from the summary in the file's metadata,
which only attributes have, or else from the first features it draws, so
they would change with the opening view. `demo/japan-domains.json` sets the
scales for `facade_color` and `roof_color`, two columns in the style menu
that are looked up in the table. `demo/domains.py` prints scales for
the columns without a summary; generate the JSON from a local copy of the
file with `uv run python demo/domains.py japan_buildings.parquet > demo/japan-domains.json`.

`demo/build-share.mjs` supplies public defaults only when query parameters
are absent, so links can override the initial view, style, or datasets.
Upload new datasets under a new release prefix instead of replacing
immutable objects, with `aws s3 cp`, which sends 8 MiB parts:

```sh
aws s3 cp japan_buildings.parquet \
  s3://carbonplan-share/tiled-geoparquet/releases/<tag>/japan_buildings.parquet \
  --cache-control "public, max-age=31536000, immutable"
```
