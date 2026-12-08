# Contributing

This is a draft format with one implementation, so expect the layout to
change while it is being evaluated.

## Development

Use Python 3.12+, Node 22+, and uv. From the repository root:

```sh
uv sync --locked --group dev
npm --prefix js ci
npm --prefix js run build
uv run ruff check python tests examples benchmarks
uv run pytest -q
npm --prefix js test
npm --prefix js run demo:bundle
```

Build JavaScript before running pytest: Python integration tests invoke the JS
reader against generated fixtures. The JS boundary-copy test
(`js/test/spill.test.mjs`) skips without a fixture in `npm --prefix js test`;
pytest supplies one and checks it. Tests generate their own small data and do
not need the Japan archives. DuckDB may download its spatial extension on
first use. CI runs both language suites and bundles the demo.

For a build smoke test without an external dataset:

```sh
uv run python examples/quickstart.py /tmp/lod-example
uv run tiled-geoparquet validate /tmp/lod-example/buildings.lod.parquet
```

This creates 5,000 synthetic rectangles to check the build pipeline, not to
demonstrate realistic map performance. Choose a fresh output directory; the
example does not overwrite existing files. To see the file in the
comparison page, run
`npm --prefix js run demo:compare -- --lod /tmp/lod-example/buildings.lod.parquet`.

To compare your own files with PMTiles and the other readers in a browser,
see [demo/README.md](demo/README.md), which also has the build and
deployment steps of the [hosted page](https://tiled-geoparquet.pages.dev/).
For a scripted five-reader measurement, see
[the comparison page](docs/comparison.md#reproducing).

## Changes and reports

- For a bug, say what data you used, what you expected and what happened. A
  small synthetic example is easier to work with than a large private
  dataset.
- A format change updates `spec/` along with the writer and reader, with a
  test that reads back what was written. The source geometry and attributes
  stay readable as an ordinary table. Changing the row order changes the
  feature ids of the tiles, which are file row numbers.
- For a performance report, it helps to have the commit, how the file was
  built, the reader versions, the tiles or route read, the style, the
  browser and device, the network, and whether caches were warm. Feature
  counts and any visible differences help too, beside bytes, requests and
  timing.
- If you compare with another tool, say whether you ran its release as
  published or changed it. One dataset, or files that draw different things,
  do not support a general speed ranking.
- Please leave generated datasets, credentials, caches and deployment state
  out of commits. Small result files and the scripts that make them are
  welcome.

Work that would help next: independent readers, conformance fixtures, other
kinds of geometry, memory measurements, thinning that adapts to measured tile
sizes, and bringing the
access design into other GeoParquet overview proposals.

## Releasing

The Python and npm packages share one version. Set it in `pyproject.toml`
and `js/package.json`, push to `main`, then publish a GitHub release with
the tag `v<version>`. The `release` workflow checks that the tag matches
both versions, builds and tests both packages, and publishes the Python
package to PyPI. Running the workflow by hand from the Actions tab builds
and tests without publishing.

The npm package is published by hand from `js/` by one of its owners:
`npm run build && npm publish`.

On PyPI the README's relative links point at the release's tag, so the
links in `README.md` stay relative.

## Repository map

| Path                       | Purpose                                                                |
| -------------------------- | ---------------------------------------------------------------------- |
| `python/tiled_geoparquet/` | Writer, the rewrite into the indexed layout, validator, CLI            |
| `js/src/`                  | Range reader, tile rendering, tile workers                             |
| `js/vendor/`               | Vendored Esri SOP reader, for the comparison page and the Node harness |
| `spec/`                    | Logical payload contract and optional physical index                   |
| `tests/`, `js/test/`       | Correctness tests and measurement harnesses                            |
| `examples/`                | Small runnable construction examples                                   |
| `benchmarks/`              | Dataset-specific builds and recorded results                           |
| `docs/`                    | Writer guide, comparison, design alternatives                          |
| `demo/`                    | Local and hosted comparison UI and deck.gl example                     |

See [THIRD_PARTY.md](THIRD_PARTY.md) before modifying or redistributing vendored
code. Package publishing and hosted dataset replacement are separate from a
source-code change; neither happens automatically in CI.
