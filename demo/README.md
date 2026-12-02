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

That bundles the reader and serves `demo/compare.html` at
`http://127.0.0.1:8094`, opened on the whole extent of the file. `--center
lon,lat` and `--zoom` set another view, and `--port` another port.
`--pmtiles` is optional and adds a pane that reads a PMTiles archive of the
same data, and `--cogp` and `--esri` paths add the other readers. For
a scripted five-reader measurement, see
[the comparison](../docs/comparison.md#reproducing).

The page is the one hosted at <https://tiled-geoparquet.pages.dev/>, and
[the comparison](../docs/comparison.md#the-hosted-page) explains its
counters. Its query parameters:

- `style=class` sets the style that the page opens with.
- `hide=id` leaves a column out of the style menu.
- `stops=name:0,10,40` sets the colour stops for a number.
- `basemap=1` adds a basemap.

A deck.gl example is hosted at <https://tiled-geoparquet.pages.dev/deck/> and
runs locally at `http://127.0.0.1:8094/demo/deck/index.html` after
`npm --prefix js run demo:compare`, where it opens the `--lod` file. It feeds
`batchToGeoArrow` output to the GeoArrow deck.gl layers.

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

The `--domains` option takes a JSON file of fixed colour scales.
`demo/japan-domains.json` sets the scales for `facade_color` and `roof_color`,
two columns in the style menu that are looked up in the table, so the
GeoParquet file has no summary for them. `demo/domains.py` prints scales for
the columns without a summary; generate the JSON from a local copy of the
file with `uv run python demo/domains.py japan_buildings.parquet > demo/japan-domains.json`.

`demo/build-share.mjs` supplies public defaults only when query parameters
are absent, so links can override the initial view, style, or datasets. It
leaves the local demo configuration unchanged. Upload new datasets under a
new release prefix instead of replacing immutable objects:

```sh
aws s3 cp japan_buildings.parquet \
  s3://carbonplan-share/tiled-geoparquet/releases/<tag>/japan_buildings.parquet \
  --cache-control "public, max-age=31536000, immutable"
```

Upload with `aws s3 cp`, which sends 8 MiB parts. Three of these files
uploaded by rclone in 64 MiB parts were served about 0.06 s slower per
request than the same bytes in 8 MiB parts.
