# Tiled GeoParquet

_The `lod_columns` extension: a layout and metadata contract for GeoParquet
files that serve a zoomable map directly. Implemented by the reference writer
and reader, the `tiled-geoparquet` Python and npm packages. Draft 0.2.0._

The key words MUST, SHOULD and MAY are to be interpreted as in RFC 2119.
'Terms', 'Layout', 'Metadata' (but for its example), 'Geometry' and 'Analysis
readers' are normative. The other sections are informative: 'Reading without
the spatial index' describes the reference reader and 'Validation' the
reference validator. Text about the reference writer states its choices, not
requirements. The optional [spatial index](SPATIAL-INDEX.md) is a physical
profile over this layout.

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
  zoom. The reference writer can force completeness from a chosen zoom;
  primary geometries without finite bounds (Layout 2), null and empty ones
  among them, are absent from every LOD. This extension records the rule's
  description; it does not define rules.

## Layout

A conforming file MUST satisfy the rules below. It MUST hold at least one
row, since an empty dataset has no overviews, and its primary geometry
column MUST be WKB in a binary column. Names in code, such as
`order`, `key.column`, `margin` and `attribute_columns.lods`, are fields of
the `lod_columns` metadata, which [Metadata](#metadata) defines. A row's
_file row index_ is its zero-based position in the file, counted across row
groups.

1. **Order.** Rows are sorted by a space-filling curve over the primary
   geometry, which `order` names.
   - _Curve._ `hilbert_webmercator` is the Hilbert curve over the Web
     Mercator world square divided into `2^depth` cells per side, numbered
     as XYZ tiles are: column `x` from the antimeridian eastward, row `y`
     from the north edge southward. Cell `(x, y)` has the index
     `hilbert(depth, x, y)`, the function that
     [key.py](../python/tiled_geoparquet/key.py) implements as
     `hilbert_key`:

     ```text
     hilbert(depth, x, y):
       n = 2^depth; h = 0
       for s = n / 2, n / 4, ..., 1:
         rx = 1 if x & s else 0; ry = 1 if y & s else 0
         h = h + s * s * ((3 * rx) XOR ry)
         if ry == 0:
           if rx == 1: x = n - 1 - x; y = n - 1 - y
           swap x and y
       return h
     ```

     At depth 1 the cells `(0, 0)`, `(0, 1)`, `(1, 1)` and `(1, 0)` have
     the indexes 0, 1, 2 and 3; `hilbert(3, 5, 2)` is 55 and
     `hilbert(10, 213, 388)` is 209185. The curve's quadtree prefix
     property makes a tile at zoom `z <= depth` with index
     `h = hilbert(z, x, y)` the key interval
     `[h * 4^(depth - z), (h + 1) * 4^(depth - z))`, so a tile's rows are
     one contiguous run.

   - _Key._ A row's key is the index at `key.depth` of the cell holding the
     centre of its primary geometry's bounds (Layout 2), in double
     precision from the exact bounds, not the float32 covering: with
     `lon = (xmin + xmax) / 2` and `lat = (ymin + ymax) / 2` in degrees,
     `x = floor((lon + 180) / 360 * 2^depth)` and
     `y = floor((1 - ln(tan φ + 1 / cos φ) / π) / 2 * 2^depth)`, where `φ`
     is `lat` in radians clamped to ±85.0511287798066°, the Mercator limit,
     and each is clamped to `0..2^depth - 1`. For example, a point at
     longitude -104.9903 and latitude 39.7392 lies in cell
     `(3495705, 6367340)` at depth 24 and has the key 56152902932275;
     shifted right by `2 * (24 - 10)` bits that is 209185, the index of
     its tile at zoom 10. `key.depth` MUST be an integer from 0 to 26, so
     every key is an exact JavaScript integer, and each zoom the file stores
     MUST be in `0..min(key.depth, 24)`: up to `key.depth` a tile is one
     interval of keys, and a copy's tile tag holds zooms up to 24 (Copies
     and hosts). The reference writer uses a depth of 24. The key is stored in the column `key.column` names, with row group statistics and a page index, so a reader finds a tile's rows from the footer, the page index and the two boundary key pages ([Reading](#reading-without-the-spatial-index)). A row whose
     primary geometry has no finite bounds (Layout 2) has a null key and
     sorts after every row with a key. The reference writer keeps the
     source order among rows with equal keys.
   - _Straddlers._ A feature whose key is outside a tile's interval but
     whose geometry reaches into the tile or within `margin` pixels of it
     (`margin / tile_size` of the tile) is a _straddler_ of the tile. A
     renderer draws each tile's shapes clipped to the tile, so a feature is
     needed only where it draws inside it, and a margin of `m` pixels holds
     a line or outline up to `2m` pixels wide drawn along the edge. A
     reader that clips a tile's geometry SHOULD keep at least `margin`
     pixels past the tile, or it cuts those strokes again.
   - _Copies and hosts._ A straddler's row is in another interval, so each
     packed LOD row holds the _boundary copies_ it hosts: for each, the tile
     it serves as `zoom << 48 | x * 2^zoom + y`, the feature's file row
     index, its geometry on that LOD's grid and its attributes. A copy's
     tile is a tile at one of the LOD's zooms, and its row index is a row
     of the file. The writer chooses which boundary copies to emit. It MUST
     store every copy it emits on the _host_ row of the tile its tag names:
     the first row in file order whose non-null key is at least the start
     of the tile's key interval, or the last row with a non-null key when
     no such row exists. A reader therefore reads the interval's rows plus
     the host row and keeps the copies whose tile is the tile's. A reader
     MUST NOT infer from a missing copy that no feature reaches the tile.
   - _Reference writer (informative)._ Its selection rule is its own
     choice. At each zoom of a shape LOD it considers only the features
     the LOD shows whose larger projected side, the Web Mercator width or
     height of their bounds, is a pixel or more at that zoom: a smaller
     shape reaches under half a pixel into another tile. It copies each
     such feature into every tile at the zoom, but the one its key is in,
     whose columns run from `floor(t_x(xmin) - m)` to `floor(t_x(xmax) + m)`
     and rows from `floor(t_y(ymax) - m)` to `floor(t_y(ymin) + m)`,
     clamped to the world: `t_x` and `t_y` are the key's `x` and `y`
     formulas at depth `z` before flooring, on the exact bounds, and
     `m = margin / tile_size`. It makes no copies on a Point LOD.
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
   column by its path joined with dots, such as `lod.f8`, so no two leaf
   columns may share one: a column whose name holds a dot MUST NOT read as
   the path of another column's nested field.
4. **LOD columns.** A top-level required struct column named by `column`
   with one nullable binary child per LOD, named by the LOD, each one Parquet leaf. The child is non-null for a row if and only if the row is shown at the LOD's zooms or hosts boundary copies there; since zooms sharing an LOD agree on row selection, that is one condition per LOD. A value is the row packed as Geometry describes: its geometry and the boundary copies it hosts, see Layout 1.
   A row whose primary geometry has no finite bounds is shown at no LOD.
5. **Attribute columns.**
   - _Struct._ When `attribute_columns.lods` lists an LOD, a top-level
     required struct column named by `attribute_columns.column` holds one
     required struct child per listed LOD, named by the LOD and in the
     order of that list, each holding one nullable flat column per
     attribute, named by the attribute and in the order of `attributes`.
     When no LOD is listed the column is absent. An LOD whose thinning
     gives an attribute values of its own MUST be listed, and a file with
     the [spatial index](SPATIAL-INDEX.md) lists every LOD.
   - _Values._ An attribute column holds a value for each row its LOD shows, those with a geometry of their own there (Geometry), and for no other row. A shown row's value is its value at that
     LOD: the source value cast to the declared type, or the value the
     thinning gave the row at that LOD, and null where that is null. Where
     the value sits depends on whether the file has the spatial index,
     which its footer's key/value metadata advertises under
     `lod_spatial_index` ([File layout](SPATIAL-INDEX.md#file-layout)).
     Without it, each value is on its own row and every other row is null. With it, the values lead the
     pages of the LOD's column chunk: within each such page, as the chunk's
     offset index bounds it, the value of the i-th row that the page shows,
     counted from zero, is on the page's i-th row, and the page's other rows
     are null ([Attribute pages](SPATIAL-INDEX.md#attribute-pages)).
   - _Types._ The column's type is the declared Arrow type, with a
     `large_string` held as `string` and an attribute with `values` held as
     the `uint8` code of its value, the value's zero-based position in
     `values` (Metadata), so Parquet holds:

     | declared type                                                      | Parquet type                                            |
     | ------------------------------------------------------------------ | ------------------------------------------------------- |
     | `bool`                                                             | BOOLEAN                                                 |
     | integer types narrower than 64 bits, and the indexes into `values` | INT32 with their INT logical type                       |
     | `int64`                                                            | INT64                                                   |
     | `uint64`                                                           | INT64 with the unsigned INT(64) logical type            |
     | `halffloat`                                                        | FIXED_LEN_BYTE_ARRAY of 2 with the FLOAT16 logical type |
     | `float`                                                            | FLOAT                                                   |
     | `double`                                                           | DOUBLE                                                  |
     | `string`, `large_string`                                           | BYTE_ARRAY with the STRING (UTF-8) logical type         |

   - _Source columns._ Every attribute is also a flat top-level source
     column of the same name. At an LOD that `attribute_columns.lods` does
     not list, a row's value is its source value cast to the declared type,
     so the source is an integer for a declared integer, a number for a
     declared float, a boolean for `bool` and a string for a string. The
     reference writer casts with Arrow's checked cast: it rejects an
     integer outside a declared integer type's range, or outside ±2^24 for
     `float` and ±2^53 for `double`, and rounds other numbers to the
     nearest value of the declared type.

The reference validator checks these rules; [Validation](#validation) lists
what it does not check.

Producers SHOULD:

- compress with a codec that decodes in a browser (the reference writer uses
  zstd), and not dictionary-encode the LOD, attribute or bbox columns; the
  reference reader also decodes dictionary pages when it reads a file
  through its footer.
- hold the attributes in attribute columns at every LOD, those showing every
  row too; the [spatial index](SPATIAL-INDEX.md#attribute-pages) requires it.

The reference writer's row groups hold about one million rows, with v1 page
headers; the source columns' pages target 16 KiB and the LOD columns' pages,
aligned to tiles, 64 KiB uncompressed. A file with the
[spatial index](SPATIAL-INDEX.md#file-layout) follows that profile's page
rules.

## Metadata

Under the `geo` key, a `lod_columns` object:

| field               | type     | meaning                                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `version`           | string   | `0.2.0`; readers reject a different major version, and while the major is 0 a different minor as well, since minors may change the layout                                                                                                                                                                                                                                                                 |
| `column`            | string   | name of the LOD struct column                                                                                                                                                                                                                                                                                                                                                                             |
| `order`             | string   | `hilbert_webmercator`, see Layout 1                                                                                                                                                                                                                                                                                                                                                                       |
| `key`               | object   | `{column, depth}`: the name of the nullable int64 key column and the curve's depth, an integer from 0 to 26, see Layout 1                                                                                                                                                                                                                                                                                 |
| `zooms`             | int[]    | every zoom the file serves, ascending                                                                                                                                                                                                                                                                                                                                                                     |
| `tile_size`         | int      | `512`, the pixels per tile the zooms and `margin` assume; the reference validator rejects any other value                                                                                                                                                                                                                                                                                                 |
| `margin`            | number   | pixels of a `tile_size` tile, from 0 to 128, past a tile's edge within which a feature centred outside the tile is considered for copying into it as a straddler, see Layout 1                                                                                                                                                                                                                            |
| `encoding`          | string   | `packed`, see Geometry                                                                                                                                                                                                                                                                                                                                                                                    |
| `pack_version`      | int      | `3`, the packed row format version; readers reject any other value                                                                                                                                                                                                                                                                                                                                        |
| `attributes`        | object[] | `{name, type, values?, summary?}` of attributes; `type` is the Arrow name of the declared type, see Geometry; optional `values`, on a string attribute only, is a dictionary of 1 to 256 pairwise distinct strings holding every value of the attribute, whose array order gives the zero-based codes (the reference writer sorts them); optional `summary` describes its values, see Attribute summaries |
| `thinning`          | object   | description of the rule used; informational                                                                                                                                                                                                                                                                                                                                                               |
| `lods`              | object   | LOD name to `{zooms, geometry_type, scale, offset, placeholder}`; `scale`, positive, and `offset` are `[x, y]` pairs in EPSG:3857 metres, `placeholder` the positive width in grid cells of the square drawn for a shape too small for the grid; the order of its members is significant, as `attribute_columns.lods` and the [spatial index](SPATIAL-INDEX.md#bootstrap) follow it                       |
| `attribute_columns` | object   | `{column, lods}`: the name of the attribute column struct and the LODs that hold the attributes in it, each once and in the order of `lods`, see Layout 5; present if and only if there are attributes                                                                                                                                                                                                    |

All fields but `attribute_columns` are required; readers MUST ignore fields they do not know, so an
optional field or member, such as an attribute's `summary`, can be added without a change of `version`. Every
zoom in `zooms` MUST appear in exactly one LOD and lie in
`0..min(key.depth, 24)` (Layout 1); `zooms` MUST be contiguous,
and `scale` and `offset` MUST be finite. Each LOD's `geometry_type` MUST be
`Point`, `MultiLineString` or `MultiPolygon`. Different LODs MAY declare
different types, and every reader decodes an LOD with its own type
(Geometry). Attribute names MUST be distinct. Every row whose primary
geometry has finite bounds MUST be shown at the finest LOD. Membership at the other LODs is the writer's
choice per LOD and need not nest: a row may be shown zoomed out and hidden
one zoom in, as tippecanoe's per-zoom dropping produces. Each LOD's `zooms`
MUST be contiguous and ascending. Which zooms share an LOD is writer policy: the
reference writer gives each zoom its own LOD until the zoom from which the
thinning keeps every row, pairs zooms from it upward, and uses one LOD for all
complete zooms when the full-detail geometry is small.

### Attribute summaries

An attribute may have a `summary` that describes the values in its source
column, so that a viewer can choose a colour ramp or a legend before it reads
any data. The summary covers the rows that the finest LOD shows. It is informational: no reader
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
the row's geometry on the LOD's grid, of the LOD's own `geometry_type`,
and, on a host row, the boundary copies it hosts with their attributes,
which the grammar calls `spill`. Everything
is an unsigned LEB128 varint of at most ten bytes, the most a 64-bit value
takes, except string bytes, which follow all of a row's varints in order, so
a reader walks the varints knowing the structure and then takes string
payloads in turn. A value ends with its last string's bytes, or with its
last varint when it holds no string bytes:

```
row      := geometry spill strings...
geometry :=
  MultiPolygon:    n, per polygon: rings, per ring: vertices, then per
                   vertex zigzag(dx) zigzag(dy)
  MultiLineString: n parts, per part: vertices, then per vertex
                   zigzag(dx) zigzag(dy)
  Point:           zigzag(x) zigzag(y)
spill    := count, per copy: tile (zoom << 48 | x * 2^zoom + y), file row
            index, geometry, attrs; the boundary copies the row hosts
            (Layout 1). x * 2^zoom + y takes the low 48 bits, which hold
            it up to zoom 24
attrs    := presence bitmap, then each present value: integers zigzag,
            float16 as its bit pattern, float32 as its bit pattern,
            float64 as its bit pattern, bool 0/1, string as its byte
            length, or its zero-based dictionary index when the attribute
            declares `values` (no trailing string bytes for dictionary
            values); a copy's attrs hold every attribute
```

`zigzag(v)` is `(v << 1) ^ (v >> 63)` on 64-bit integers. In each ring or
line part, the first vertex's `dx` and `dy` are its grid coordinates and
each later vertex's are its steps from the vertex before; nothing carries
over between rings, parts or polygons. `vertices` counts the stored
vertices. A Point's `x` and `y` are its grid coordinates. A decoded grid
coordinate is `offset[0] + scale[0] * x` and `offset[1] + scale[1] * y` in
EPSG:3857 metres, with `scale` and `offset` per LOD: the transform of COGP's
`quantized_geoarrow`, applied in Web Mercator rather than the primary
geometry's CRS, in one private byte format a COGP reader cannot decode.
Grid coordinates MUST fit in a signed 32-bit integer.

The presence bitmap is one varint whose bit `i`, of value `2^i`, is set
when attribute `i`, counted in the order of `attributes`, has a value; a
clear bit means null, and no value follows for it. The present values
follow in that order. `strings` are the bytes of every string a row's
varints give a length for, in the order of those lengths: by copy, and
within a copy by attribute.

A polygon has at least one ring. Its first ring is its exterior and the
rest are its holes; a ring may wind either way, and the reference reader
orients rings by their position. A ring is stored without its closing
vertex and has at least three stored vertices; a reader closes it by
repeating its first vertex, so decoded rings are closed as WKB and GeoArrow
expect. Every line part has at least two vertices. A shape row shown only to
host copies has a count `n` of 0, zero polygons or parts, and empty geometry
is otherwise never written. A Point has no empty form, so every non-null
value of a Point LOD is a row the LOD shows; the reference writer gives
Point LODs no copies. Ring steps make a building a handful of one-byte
varints: a default placeholder square with no copies packs to 12 to 20
bytes before compression, a footprint to about two bytes per vertex.

The reference writer projects the primary geometry to Web Mercator vertex
by vertex, with latitude clamped to the Mercator limit rather than clipped,
uses a quarter of the LOD's finest zoom pixel as `scale` and the dataset's
minimum corner as the origin, and rounds half away from zero. It rejects an
extent too wide for the finest zoom's grid to fit in 32 bits. It chooses
to give every LOD one geometry type, that of the source's family: `Point`
for points and multipoints, `MultiLineString` for lines and `MultiPolygon`
for polygons, and it rejects a source that mixes them. A Point LOD's value
is one point, which the reference writer puts at the centre of a feature's bounds, which
the cell of its key holds. In the reference writer, a polygon narrower in
both directions than its placeholder square, or empty or invalid after
snapping to the LOD's grid, becomes that square: `placeholder` cells on a
side and at least one, on the grid cell holding its centroid or, for a
shape with none, the centre of its bounds. The default is half a pixel
before the square's corners round to the grid, so a thinned set of
buildings zoomed out reads as a faint texture of its density, as
tippecanoe's tiny-polygon squares do. A line shorter than a cell in both
directions becomes a segment `placeholder` cells long from its centroid's
cell. The quarter-pixel grid is close to tippecanoe's eighth-pixel
tolerance; features a pixel or two across keep their own shape.

Attributes keep their declared Arrow types and nulls. A file has at most 64,
a bit of a copy's presence bitmap each. The types, by the Arrow names that
`type` holds, are `int8`, `int16`, `int32`, `int64`, `uint8`, `uint16`,
`uint32`, `uint64`, `halffloat`, `float`, `double`, `bool`, `string` and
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
2. For a tile at zoom z choose the LOD containing z. Coarser than the
   first of `zooms`, use the coarsest LOD; no copy is tagged with a tile at
   such a zoom, so the tile has only its own rows. Finer than the finest
   zoom, read the primary geometry instead: every row with a covering is
   shown at the finest LOD (Metadata), so the bbox pages alone choose the
   rows, skipping null pages and null coverings, and their exact WKB is
   small at those zooms.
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
   geometry is a feature, and each copy on the host whose tile is this tile
   is a feature with the copy's file row index as its id. A copy's
   attributes are those it packs. An own feature's attributes come from the
   LOD's attribute column, or, at an LOD the column does not hold, from the
   source column cast to the declared type; the reference reader reads them
   by row once the tile is decoded, a further request round. In a file with
   the spatial index, the value is not on the feature's row (Layout 5): the
   reader counts the rows with a geometry of their own from the first row of
   the feature's LOD page, and the feature's position among them, counted
   from zero, is the row of that page that holds its value.
6. Points are clipped to the tile; polygons and lines are clipped by the
   tile encoder. The feature id in the Mapbox Vector Tile (MVT) is the file
   row index.

No bbox statistics or pages are read for an LOD tile; the covering serves
analysis readers and the primary geometry fallback.

The reference JS reader returns an integer attribute as a JavaScript number,
on this path and the indexed one, so exactly only up to 2^53 in magnitude.
Past that it raises no error and rounds the value to 53 significant bits.
The reference Python reader, `read_overview`, decodes in 64 bits and returns
every integer attribute exactly.

## Choosing zooms

The extension does not fix zooms: a writer MAY choose them by any rule, and
`zooms` records them (Metadata). [Zooms](../docs/usage.md#zooms) in the writer guide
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
columns whose values look like table values but are not: in a file with the
spatial index a value is on a leading row of its page, not on the row it
describes, so a query that reads the column pairs its values with other rows
and raises no error. Only a tile reader, which counts the rows each LOD page
shows (Layout 5), matches the values to rows. A query of the table takes a
row's attribute from the source column, which holds each row's value on its
own row, and a reader can drop both payload columns.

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
every row with a key and no LOD shows a row without one, that every copy
is on the host row of the tile its tag names, and the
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
