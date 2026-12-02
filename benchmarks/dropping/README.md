# Japan build: display density and integrity

This directory holds the measurements behind the Tiled GeoParquet file of the
[comparison](../../docs/comparison.md#the-tiled-geoparquet-build): how its
thinning budgets were calibrated against the PMTiles archive, and the checks
that the build kept every source row.

## files

- `demo-density.json`: the density profile of an uncalibrated build, from
  which the recipe scales its budgets; 66 tiles at z6 to z14 around the eight
  calibration locations.
- `calibrated-density.json`: the profile of the calibrated build against
  PMTiles on the same 66 calibration tiles.
- `calibrated-density-held-out.json`: the profile of the calibrated build on
  46 held-out tiles at z6 to z14.
- `analysis-check.json`: the source-to-output checksum, written by
  [`benchmarks/check-analysis.py`](../check-analysis.py), with the 23 source
  columns it hashes and the row count, XOR, sum and run time for each file.
- `ranges.json`: cold single-tile reads of local copies of this build's
  GeoParquet file (`single`) and the PMTiles archive (`pmtiles`) at seven
  tiles from z8 to z15: the bytes, requests and milliseconds of the open, the
  cold tile and the next tile, with the tiles' feature counts, from one run
  with no added latency.

The density profiles are written by
[`js/test/dropping-profile.mjs`](../../js/test/dropping-profile.mjs). Each
entry is one XYZ tile, with the features, summed polygon area, features
wholly inside the tile and area quantiles of each archive's tile.

## display density

The build recipe, [`benchmarks/write-japan-tippecanoe.py`](../write-japan-tippecanoe.py),
applies `drop_smallest` followed by `tiny_polygons`. Its estimated-byte
thinning budgets were calibrated against PMTiles feature counts: 1,080,000 at
z8, 730,000 at z11, and 750,000 at z12. Other zooms use 1,300,000 through z8
and 850,000 above it. These are Japan-specific construction choices, not
format requirements or general library defaults. They tune area-based
selection rather than reproduce tippecanoe's compressed-tile feedback
algorithm.

The density profiles compare matching XYZ tiles of the two archives, with no
properties requested from the Tiled GeoParquet reader. Counts include
tile-boundary copies, which the two archives draw differently: a GeoParquet
tile carries neighbouring features within two pixels of its edge, a PMTiles
tile within tippecanoe's default buffer of ten. Calibration uses eight
locations across Japan. Validation uses separate tiles around Hiroshima,
Sendai, Kyoto, Naha, Narita and rural Niigata; coarse tiles shared with
calibration are excluded, so four validation tiles remain at z8.

| Sample      | Zoom | GeoParquet features | PMTiles features | Difference |
| ----------- | ---: | ------------------: | ---------------: | ---------: |
| Calibration |    8 |             242,477 |          249,738 |     -2.91% |
| Calibration |   11 |              85,050 |           89,253 |     -4.71% |
| Calibration |   12 |             133,715 |          138,574 |     -3.51% |
| Validation  |    8 |              37,889 |           39,060 |     -3.00% |
| Validation  |   11 |              43,254 |           44,244 |     -2.24% |
| Validation  |   12 |              65,245 |           67,332 |     -3.10% |

Counting only features wholly inside each tile, GeoParquet has 1.4% to 2.2%
more than PMTiles in every row. These aggregate counts do not guarantee
identical feature selection or visual coverage. At z8, Chiba and Sapporo have
about 12% fewer features than PMTiles in all, but 1.2% and 1.4% more inside
the tile. The profiles also record summed polygon area and interior polygon
area quantiles; summed area is not raster union coverage.

## integrity

The recipe takes source, staging-output and indexed-output paths. It uses
private build phases to check the output between them; the public `write()`
does the whole build in one call ([writer guide](../../docs/usage.md)).

Source against writer output: all 53,742,978 rows pass count, XOR and sum
checks of whole-row hashes across all 23 source analytical columns, including
IDs and original geometry (`analysis-check.json`). This is a multiset
checksum, not an exact equality proof.

Writer output against indexed output,
compared by [`benchmarks/check-table.py`](../check-table.py): the schema
metadata is equal, and every column of every row compares equal, bbox values
included, except the attribute columns. The indexed file holds each page's
attribute values on the first rows of that page rather than on the rows they
describe, so the check compares each attribute's values in order, and all
340,809,878 of them are equal.
