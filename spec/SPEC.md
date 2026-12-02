# Tiled GeoParquet

_The `lod_columns` extension: a layout and metadata contract for GeoParquet
files that serve a zoomable map directly. Implemented by the writer and reader in this repository. Draft 0.2.0._

The key words MUST, SHOULD and MAY are to be interpreted as in RFC 2119.
'Layout', 'Metadata' and 'Geometry' are normative; 'Reading without the
spatial index' describes the reference reader and is informative. The optional
[spatial index](SPATIAL-INDEX.md) is a physical profile over this layout.

## Goal

One GeoParquet file is both the dataset and the map source. Every feature is
stored exactly once with its lossless geometry. A renderer reads, per tile,
bytes comparable to a pre-cut vector tile. A reader that does not know this
extension sees ordinary GeoParquet with a bbox covering, Hilbert key, and LOD
column alongside the source columns.

## Terms

- **Zoom**: Web Mercator zoom for 512 px tiles. `tile_size` in metadata
  records the assumption.
- **CRS**: zooms, grids and tiles are Web Mercator. The primary geometry
  MUST be OGC:CRS84: `crs` omitted (GeoParquet's default), or an explicit
  OGC:CRS84 or EPSG:4326 in x/y order, with planar edges. An explicit null
  `crs` means unknown and does not qualify. LOD geometry is stored in
  EPSG:3857 metres, so a grid cell is the same size on screen at every
  latitude; the bbox covering stays in the primary geometry's degrees.
- **LOD**: one stored display representation (row selection, attribute
  values and geometry) serving a contiguous range of zooms. Zooms may share
  an LOD only when row selection and attribute values agree, and an LOD uses
  its finest zoom's grid.
- **LOD column**: one nullable binary child per LOD in the required struct
  that `column` names. Each value packs quantized geometry and any boundary copies it
  hosts, with their attributes.
- **Attribute**: a source column a renderer styles with, declared in
  metadata with the type the LODs hold it in. A row's own value is in an
  attribute column at an LOD that has one (Layout 5) and in the source column
  of the same name at any other LOD, so a tile reads it only when a style
  asks for it. The boundary copies of the row pack it (Geometry).
- **Thinning**: the rule selecting displayed features independently at each
  zoom. Membership need not nest across zooms. The reference writer can force
  completeness from a chosen zoom; primary geometries without finite bounds
  (Layout 2), null and empty ones among them, remain absent from display
  LODs. This extension records the rule's description; it does not define
  rules.

## Layout

A conforming file MUST satisfy the rules below. Names in code, such as
`order`, `key.column`, `margin` and `attribute_columns.lods`, are fields of
the `lod_columns` metadata, which [Metadata](#metadata) defines.

1. **Order.** Rows are sorted by a space-filling curve over the primary
   geometry, which `order` names.
   - _Curve._ `hilbert_webmercator` is the standard Hilbert curve over the
     Web Mercator world square divided into `2^depth` cells per side,
     numbered as XYZ tiles are, on the cell holding the bbox centre with
     latitude clamped to the Mercator limit. The curve's quadtree prefix
     property makes a tile at zoom `z <= depth` with Hilbert index `h` the
     key interval `[h * 4^(depth - z), (h + 1) * 4^(depth - z))`, so a
     tile's rows are one contiguous run.
   - _Key._ The key is stored in the column `key.column` names, with row
     group statistics and a page index. A reader finds a tile's row groups
     from the footer, its key pages from the page index, and its exact rows
     by reading the two boundary key pages, then reads only those rows of
     the LOD column. A row whose primary geometry has no finite bounds
     (Layout 2) has a null key and sorts after every row with a key.
   - _Straddlers._ A feature centred outside a tile whose geometry reaches
     into the tile or within `margin` pixels of it (`margin / tile_size` of
     the tile) is a _straddler_. A renderer draws each tile's shapes clipped
     to the tile, so a feature is needed only where it draws inside it, and
     a margin of `m` pixels holds a line or outline up to `2m` pixels wide
     drawn along the edge. A reader that clips a tile's geometry SHOULD keep
     at least `margin` pixels past the tile, or it cuts those strokes again.
   - _Copies and hosts._ A straddler's row is in another interval, so each
     packed LOD row holds the boundary copies it hosts: for each, the tile it
     serves as `zoom << 48 | x * 2^zoom + y`, the feature's file row index,
     its geometry on that LOD's grid and its attributes. A copy's tile is a
     tile at one of the LOD's zooms, and its row index is a row of the file.
     The writer MUST place every copy a tile needs on the tile's _host_: the
     first row whose key is at or past the tile's interval start, or the
     last row with a non-null key when none is. A row shown only to host
     copies has an empty geometry. A reader therefore reads the interval's
     rows plus the host row and keeps the copies whose `tile` is the tile's.
   - _Reference writer._ It copies only shapes a pixel or larger at the
     zoom, and so no points: a smaller shape reaches under half a pixel into
     another tile. The per-row uniform `u` it hands thinnings is a hash of
     the geometry bytes, so it does not depend on sort order.
2. **Covering.** A nullable `bbox` struct column of four required float32
   values, `xmin`, `ymin`, `xmax` and `ymax`, declared as the primary
   geometry's GeoParquet bbox covering at the paths `["bbox", "xmin"]`
   and so on, in `geo` metadata of GeoParquet 1.1 or a later 1.x, with column
   statistics on
   every row group, and a column index (page statistics) and offset index on
   each of its four leaves. A geometry's bounds are the least and greatest x
   and y of its coordinates with NaN values left out, and are finite when
   all four exist and are finite: a null or empty geometry has none, nor
   does one whose x or y values are all NaN, and one with an infinite
   coordinate has an infinite bound. A row's covering MUST be its primary
   geometry's finite bounds rounded outward to float32: `xmin` and `ymin` to
   the greatest float32 at most them, `xmax` and `ymax` to the least at
   least them. A row whose primary geometry has no finite bounds has a null
   covering, so statistics hold only real bounds and a page of such rows is
   a null page of the column index; the row keeps its WKB as the source had
   it. A reader may therefore take a row's bbox from its WKB or its covering
   and select the same rows.
3. **Page indexes.** Every column has an offset index. A reader names a leaf
   column by its dotted path, so no two leaf columns share one: a column
   whose name holds a dot MUST NOT read as the path of another column's
   nested field.
4. **LOD columns.** A top-level required struct column named by `column`
   with one nullable binary child per LOD, named by the LOD. The child is
   non-null for a row when it is shown at the LOD's zooms or hosts boundary copies;
   since zooms sharing an LOD agree on row selection, that is one condition
   per LOD. Each child is a nullable `binary` column, one Parquet leaf,
   holding the row packed as Geometry describes: its geometry and the
   boundary copies it hosts, see Layout 1. A row whose primary geometry has
   no finite bounds is shown at no LOD.
5. **Attribute columns.**
   - _Struct._ When `attribute_columns.lods` lists an LOD, a top-level
     required struct column named by `attribute_columns.column` holds one
     required struct child per listed LOD, in that order and named by the
     LOD, each holding one nullable flat column per attribute, in metadata
     order and named by the attribute. When no LOD is listed the column is
     absent. An LOD whose thinning gives an attribute values of its own MUST
     be listed, and a file with the [spatial index](SPATIAL-INDEX.md) lists
     every LOD.
   - _Values._ A column holds a value only for a row the LOD shows, one with
     its own geometry there: that row's value at the LOD, the source value
     cast to the declared type, or the value the thinning gave the row at
     that LOD, null where that is null. In a file without the spatial index
     the value is on the row itself. In a file with it the values lead the
     pages of the LOD's column chunk, which its offset index bounds: the
     value of the i-th row a page shows is on that page's i-th row, and the
     page's other rows are null
     ([Attribute pages](SPATIAL-INDEX.md#attribute-pages)).
   - _Types._ The column's type is the declared Arrow type, with a
     `large_string` held as `string` and an attribute with `values` held as
     the `uint8` zero-based index into them, so Parquet holds:

     | declared type                                                      | Parquet type                                            |
     | ------------------------------------------------------------------ | ------------------------------------------------------- |
     | `bool`                                                             | BOOLEAN                                                 |
     | integer types narrower than 64 bits, and the indexes into `values` | INT32 with their INT logical type                       |
     | `int64`, `uint64`                                                  | INT64                                                   |
     | `halffloat`                                                        | FIXED_LEN_BYTE_ARRAY of 2 with the FLOAT16 logical type |
     | `float`                                                            | FLOAT                                                   |
     | `double`                                                           | DOUBLE                                                  |
     | `string`, `large_string`                                           | BYTE_ARRAY                                              |

   - _Source columns._ Every attribute is also a flat top-level source
     column of the same name, whose values an LOD that is not listed shows,
     cast to the declared type: so the source is an integer for a declared
     integer, a number for a declared float, a boolean for `bool` and a
     string for a string.

The reference validator checks these rules; [Validation](#validation) lists
what it does not check.

The following SHOULD hold and are what the reference writer does:

- Row groups of about one million rows; analytical pages target 16 KiB and
  tile-aligned overview pages target 64 KiB uncompressed, with v1 page headers.
  These are writer policies, not requirements on other producers. A file with
  the [spatial index](SPATIAL-INDEX.md#file-layout) follows that profile's
  page rules.
- Compression that decodes in a browser (zstd); no dictionary encoding on
  LOD, attribute or bbox columns. The standard footer reader also handles
  dictionary pages.
- Every LOD holds the attributes in attribute columns, those showing every
  row too; the [spatial index](SPATIAL-INDEX.md#attribute-pages) requires it.

## Metadata

Under the `geo` key, a `lod_columns` object:

| field               | type     | meaning                                                                                                                                                                                                                                                                           |
| ------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `version`           | string   | `0.2.0`; readers reject a different major version, and while the major is 0 a different minor as well, since minors may change the layout                                                                                                                                         |
| `column`            | string   | name of the LOD struct column                                                                                                                                                                                                                                                     |
| `order`             | string   | `hilbert_webmercator`, see Layout 1                                                                                                                                                                                                                                               |
| `key`               | object   | `{column, depth}`: the nullable int64 column holding each row's Hilbert index at `depth` of its Web Mercator cell, with statistics and a page index, see Layout 1                                                                                                                 |
| `zooms`             | int[]    | every zoom the file serves, ascending                                                                                                                                                                                                                                             |
| `tile_size`         | int      | `512`, the pixels per tile the zooms assume                                                                                                                                                                                                                                       |
| `margin`            | number   | pixels of a `tile_size` tile, from 0 to 128, past a tile's edge within which a feature centred outside the tile is copied into it as a straddler, see Layout 1                                                                                                                    |
| `encoding`          | string   | `packed`, see Geometry                                                                                                                                                                                                                                                            |
| `pack_version`      | int      | `3`, the packed row format version; readers reject any other value                                                                                                                                                                                                                |
| `attributes`        | object[] | `{name, type, values?, summary?}` of attributes; `type` is the Arrow name of the declared type, see Geometry; optional `values` is a string dictionary of 1 to 256 strings holding every value of the attribute; optional `summary` describes its values, see Attribute summaries |
| `thinning`          | object   | description of the rule used; informational                                                                                                                                                                                                                                       |
| `lods`              | object   | LOD name to `{zooms, geometry_type, scale, offset, placeholder}`; `scale`, positive, and `offset` are `[x, y]` pairs in EPSG:3857 metres, `placeholder` the positive width in grid cells of the square drawn for a shape too small for the grid                                   |
| `attribute_columns` | object   | `{column, lods}`: the name of the attribute column struct and the LODs that hold the attributes in it, in declared order, see Layout 5; present if and only if there are attributes                                                                                               |

All fields but `attribute_columns` are required; readers MUST ignore fields they do not know, so an
optional field or member, such as an attribute's `summary`, can be added without a change of `version`. Every
zoom in `zooms` MUST appear in exactly one LOD and lie in `0..key.depth`, so
each tile is one interval of keys (Layout 1), and be at most 24, the finest
zoom a copy's tile tag holds; `zooms` MUST be contiguous,
and `scale` and `offset` MUST be finite. Every row whose primary geometry
has finite bounds MUST
be shown at the finest LOD. Membership at the other LODs is the writer's
choice per LOD and need not nest: a row may be shown zoomed out and hidden
one zoom in, as tippecanoe's per-zoom dropping produces. An LOD's zooms are
contiguous and ascending. Which zooms share an LOD is writer policy: the
reference writer gives each zoom its own LOD until the zoom from which the
thinning keeps every row, pairs zooms from it upward, and uses one LOD for all
complete zooms when the full-detail geometry is small.

### Attribute summaries

An attribute may have a `summary` that describes the values in its source
column, so that a viewer can choose a colour ramp or a legend before it reads
any data. The summary covers the rows that the finest LOD shows, which are the
rows whose primary geometry has finite bounds. It is informational: no reader
needs it to decode a tile. It does not cover values that a thinning
assigns to rows at an LOD (Layout 5).

| field       | type      | present                                      | meaning                                                                                                                                                                                                                                              |
| ----------- | --------- | -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `count`     | int       | always                                       | number of rows whose value is not null                                                                                                                                                                                                               |
| `min`       | number    | when a number has at least one finite value  | smallest finite value                                                                                                                                                                                                                                |
| `max`       | number    | whenever `min` is present                    | largest finite value                                                                                                                                                                                                                                 |
| `quantiles` | number[5] | whenever `min` is present                    | the 0.02, 0.25, 0.5, 0.75 and 0.98 quantiles of the finite values; each is the smallest value `v` such that at least that share of the finite values are less than or equal to `v`                                                                   |
| `counts`    | int[]     | for a string with `values`, and for a `bool` | for a string, the number of rows with each entry of `values`, in the same order; for a `bool`, the number of rows that are false, then the number that are true. The counts add up to `count`. A value that only a thinning assigns has a count of 0 |

`min`, `max` and `quantiles` are values of the declared type, written as the
exact number that a reader decodes. A `float` attribute whose value is 2.4 is
therefore written as 2.4000000953674316. From `min` through the quantiles to
`max`, each value is greater than or equal to the one before. An integer attribute with at least one value has all
three fields. The reference writer writes a summary for every attribute. The
copy of this metadata in a [spatial index](SPATIAL-INDEX.md) root may omit
summaries, so a reader that opens a file through its root has a summary only
if the root includes it. Every summary is in the footer's copy.

### Example

Abbreviated metadata for a building file with two attributes, under the
`geo` key beside the usual GeoParquet fields (only two LOD entries shown).
`f8` shows a fraction of the rows and `f13` every row; each holds both
attributes in an attribute column, `class` as an index into its values:

```json
"lod_columns": {
  "version": "0.2.0",
  "column": "lod",
  "order": "hilbert_webmercator",
  "key": { "column": "hilbert", "depth": 24 },
  "zooms": [2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16],
  "tile_size": 512,
  "margin": 2,
  "encoding": "packed",
  "pack_version": 3,
  "attributes": [
    {
      "name": "height",
      "type": "float",
      "summary": { "count": 3369587, "min": 0.5, "max": 634, "quantiles": [2.5, 4.25, 6.75, 8.5, 18] }
    },
    {
      "name": "class",
      "type": "string",
      "values": ["commercial", "house"],
      "summary": { "count": 4585929, "counts": [69790, 4516139] }
    }
  ],
  "attribute_columns": { "column": "lod_attributes", "lods": ["f8", "f13"] },
  "thinning": { "name": "combine(size_threshold(4), drop_rate(2.5))" },
  "lods": {
    "f8": { "zooms": [8], "geometry_type": "MultiPolygon", "scale": [76.437, 76.437], "offset": [-11699678.5, 4807984.5], "placeholder": 2 },
    "f13": { "zooms": [13, 14], "geometry_type": "MultiPolygon", "scale": [1.1943, 1.1943], "offset": [-11699678.5, 4807984.5], "placeholder": 2 }
  }
}
```

and the physical schema, with the source attributes and `geometry` as the
source had them:

```
bbox: struct<xmin: float not null, ymin: float not null, xmax: float not null, ymax: float not null>
hilbert: int64
lod: struct<
  f8: binary,
  f13: binary
> not null
lod_attributes: struct<
  f8: struct<height: float, class: uint8> not null,
  f13: struct<height: float, class: uint8> not null
> not null
height: float
class: string
geometry: binary (WKB)
```

## Geometry

Every LOD value is one packed row, a byte string a tile reads in one run:
the row's geometry on the LOD's grid and, on a host row, the boundary copies
it hosts with their attributes, which the grammar calls `spill`. Everything
is an unsigned LEB128 varint of at most ten bytes, the most a 64-bit value
takes, except string bytes, which follow all of a row's varints in order, so
a reader walks the varints knowing the structure and then takes string
payloads in turn. A value ends with its last string's bytes, or with its
last varint when it holds no string bytes:

```
row    := geometry spill strings...
geometry :=
  MultiPolygon:    n, per polygon: rings, per ring: vertices, then per vertex
                   zigzag(dx) zigzag(dy), steps within the ring and the first
                   vertex from the origin; the closing vertex is not stored
  MultiLineString: n parts, per part: vertices, steps as above
  Point:           zigzag(x) zigzag(y)
spill  := count, per copy: tile (zoom << 48 | x * 2^zoom + y), file row
          index, geometry, attrs; the boundary copies the row hosts
          (Layout 1). x * 2^zoom + y takes the low 48 bits, which hold it
          up to zoom 24
attrs  := presence bitmap (one varint, bit i for attribute i in metadata
          order), then each present value: integers zigzag, float16 as its
          bit pattern, float32 as its bit pattern, float64 as its bit
          pattern, bool 0/1, string as its byte length, or its zero-based
          dictionary index when the attribute declares `values` (no trailing
          string bytes for dictionary values); a copy's attrs hold every
          attribute
```

`zigzag(v)` is `(v << 1) ^ (v >> 63)`. A decoded grid coordinate is
`offset + scale * integer` in EPSG:3857 metres, with `scale` and `offset` per
LOD: the transform of COGP's `quantized_geoarrow`, applied in Web Mercator
rather than the primary geometry's CRS, in one private byte format a COGP
reader cannot decode. Grid coordinates MUST fit in a signed 32-bit integer.
A polygon ring is stored without its closing vertex and has at least three
stored vertices; a reader closes it by repeating its first vertex, so decoded
rings are closed as WKB and GeoArrow expect. Every line part has at least two
vertices, and a row shown only to host copies has zero polygons; empty
geometry is otherwise never written. Ring steps make a building a handful of
one-byte varints: a default placeholder square with no copies packs to 12 to 20 bytes before
compression, a footprint to about two bytes per vertex.
The reference writer projects the primary geometry to Web Mercator, with
latitude clamped to the Mercator limit, and uses a quarter of the LOD's
finest zoom pixel as `scale` and the dataset's minimum corner as the origin.
Quantization rounds half away from zero. The reference writer rejects an extent too
wide for the finest zoom's grid to fit in 32 bits.

A family keeps its geometry type at every zoom. A point family's value is
one point, and the reference writer draws a MultiPoint at the centre of its
bounds, which the cell of its key holds. A polygon narrower in both
directions than its placeholder square, or empty or invalid after snapping
to the LOD's grid, becomes that square: `placeholder` cells on a side and at
least one, on the grid cell holding its centroid or, for a shape with none,
the centre of its bounds. The default is half a pixel before the square's
corners round to the grid,
so a thinned set of buildings zoomed out reads as a faint
texture of its density, as tippecanoe's tiny-polygon squares do. A line
shorter than a cell in both directions becomes a segment `placeholder`
cells long from its centroid's cell. The quarter-pixel grid is close to
tippecanoe's eighth-pixel tolerance; features a pixel or two across keep
their own shape.

Attributes keep their declared Arrow types and nulls. A file has at most 64,
a bit of a copy's presence bitmap each. The types are the integer types
(`int8` to `uint64`), `halffloat`, `float`, `double`, `bool`, `string` and
`large_string`. Integers are zigzagged as int64, so a uint64 attribute value
MUST NOT exceed 2^63 - 1; the reference writer rejects one on any row,
whether or not the row has copies. A float is held in its declared type, so
a source column declared `halffloat` has each value rounded to the nearest
half-precision float, ties to even, in its attribute columns and copies,
where it packs as a varint of at most two bytes in [0, 2) and of three
otherwise. A finite value that would round to infinity in the declared type
MUST NOT be held, and the reference writer rejects it; NaN and the
infinities are held as themselves. A copy MUST hold the attribute values its
row has at the LOD: a thinning that overrides an attribute writes the
overridden value, cast to the declared type, into that LOD's attribute
column for the row and onto its copies, so a feature reads the same in every
tile it reaches.

## Reading without the spatial index

The indexed map path is described in [SPATIAL-INDEX.md](SPATIAL-INDEX.md).
The logical layout alone is enough to read a tile; this is how the reference
reader serves files without the index and how it reaches analytical rows.

1. Read the footer. The reference HTTP source first probes the first 16 KiB
   for the [spatial index](SPATIAL-INDEX.md), which bypasses this algorithm
   for LOD tiles. Otherwise it reads a 64 KiB tail and any missing footer bytes
   and validates `lod_columns`.
2. For a tile at zoom z choose the LOD containing z, clamping to the
   coarsest LOD below `zooms`. Finer than the finest zoom, read the primary
   geometry instead: every row with a covering is shown at the finest LOD, so
   the bbox pages alone choose the rows, skipping null pages and null
   coverings, and their exact WKB is small at those zooms.
3. The tile's key interval, see Layout 1. Candidate row groups: those whose
   key statistics intersect it, plus the host group, the first group whose
   maximum key is at or past the interval start, or the last group with
   keys when none is.
4. In each group, the interval's two boundaries: the first rows whose keys
   are at or past its start and its end. Keys are sorted, so the page index
   places each boundary in the first key page whose maximum reaches it, on
   that page's first row when its minimum does too; only a key page a
   boundary falls inside is read. The rows between the boundaries are the
   tile's own, and the start boundary is the host. When no key reaches the
   interval start, the host is the last row with a key, read from the last
   key page that has one.
5. Read the LOD column's pages overlapping the own rows and the host,
   merging adjacent pages into one range. Decode each row: an own row with
   geometry is a feature, and each hosted copy whose tile is this tile is a
   feature with the copy's row index as its id. A copy's attributes are those
   it packs. An own feature's attributes are its row's values in the
   LOD's attribute column, or in the source column cast to the declared type
   at an LOD without one; the reference reader reads them by row once the
   tile is decoded, a further request round. In a file with the spatial
   index read this way, the attribute column holds them on the row of the
   feature's LOD page at its position among the rows that page shows, so the
   reader counts the rows with a geometry of their own from the page's
   first.
6. Points are clipped to the tile; polygons and lines are clipped by the
   tile encoder. The MVT feature id is the file row index.

No bbox statistics or pages are read for an LOD tile; the covering serves
analysis readers and the primary geometry fallback.

The reference JS reader returns an integer attribute as a JavaScript number,
on this path and the indexed one, so exactly only up to 2^53 in magnitude.
Past that it raises no error and rounds the value to 53 significant bits.
The reference Python reader, `read_overview`, decodes in 64 bits and returns
every integer attribute exactly.

## Choosing zooms

The extension does not fix zooms. Writers SHOULD record the zooms in `zooms`
and MAY use any rule. [Zooms](../docs/usage.md#zooms) in the writer guide
describes how the reference writer derives them from the data when they are
not given. It also keeps every row at a zoom whose thinning keeps 99.99% of
rows or more.

## Analysis readers

Nothing here changes the primary geometry or attribute columns. `SELECT
count(*)`, spatial joins and attribute queries are correct with no filter.
The `bbox` column is the standard 1.1 covering.

The LOD column and the attribute column are tile payloads, and an analysis
of the table MUST leave both out. The LOD column is a struct of binary
columns in the packed encoding. The attribute column is a struct of typed
columns that decode as table values and are not: in a file with the spatial
index a value is on a leading row of its page, not on the row it describes,
so a query that reads the column pairs its values with other rows and raises
no error. Overview readers match the values to rows. A query of
the table takes a row's attribute from the source column, which holds every
row's on its own row, and a reader can drop both payload columns.

The reference writer keeps
statistics and page indexes on the source's scalar columns, so a filter on
one, such as an ID or a region code, skips row groups and pages that cannot
match.

## Validation

The reference validator, `tiled-geoparquet validate`, checks a file against
Layout, Metadata and Geometry; [Validation](../docs/usage.md#validation) in
the writer guide describes running it. Quick mode checks the metadata, the
schema and a sample of the first row group. Only full mode, which reads
every row, checks that the keys ascend with the null keys last, that the
covering and the key are null on the same rows, that the finest LOD shows
every row with a key and no LOD shows a row without one, and the
[spatial index](SPATIAL-INDEX.md#validation) against the footer.

Neither mode checks that a key is the Hilbert index of its row's cell, or
that `values` holds every value of its source column, and neither proves
polygon topology or compares an overview's simplification with the primary
WKB. A conformance suite with fixtures is open work.

## Relation to other proposals

The primary geometry is WKB in both GeoParquet 1.1 and 2.0. GeoParquet 2.0
requires Parquet's `GEOMETRY` or `GEOGRAPHY` type on it and allows no other
encoding, which is why the GeoArrow-shaped integer geometry appears only in
the LOD columns. This layout stays on 1.1 because its writer stores the WKB
without the `GEOMETRY` type; 2.0 keeps the bbox covering as optional. The
`lod_columns` metadata could become an extension of
[GeoParquet PR 299](https://github.com/opengeospatial/geoparquet/pull/299)
once that is settled. [Comparison](../docs/comparison.md#relation-to-other-proposals)
describes COGP, tylertoo, GeoParquet with baked PMTiles, PR 299 and Esri
Spatially Optimized Parquet.

## Open questions

- Whether the overviews should be an ordinary table instead of packed rows:
  one row per shown feature per level and per boundary copy, geometry as
  COGP's `quantized_geoarrow` shape, tile-sized row groups and a directory
  over them. Any Parquet reader could then open the overviews;
  [design alternatives](../docs/design-alternatives.md#standard-overview-table-with-tile-sized-row-groups)
  measures what it costs in bytes, requests and storage.
- Poles and the antimeridian. Overview geometry is clamped at the Mercator
  limit vertex by vertex rather than clipped, and a feature crossing ±180°
  is neither split nor indexed on both sides.
- Partitioned datasets: one manifest listing files and their extents.
- Whether to order the table coarse-first for readers that do not know the
  format, as COGP does, so QGIS draws the coarse selection before the rest.
  [Design alternatives](../docs/design-alternatives.md#coarse-prefix-versus-one-order)
  measures what QGIS gains and the extra requests the indexed reader pays.
