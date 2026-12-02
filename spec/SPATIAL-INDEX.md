# Tiled GeoParquet spatial page index, version 4

An optional physical profile of a [Tiled GeoParquet](SPEC.md) file. The
logical `geo.lod_columns` metadata and every table value stay as they are,
except that an attribute column's values lead the pages of their LOD
([Attribute pages](#attribute-pages)). The profile decides where column
chunks and pages sit. It adds directories over the overview pages, over the
primary geometry's own pages, over each flat column's pages by row, and over
the pages of the attributes. With them a reader finds a tile's pages, and
the pages of any flat column for the tile's rows, from the first 16 KiB of
the file without reading the footer, at every zoom and past the finest LOD.
Where a style uses an attribute, the leaves listing its pages are read in
the same request round as the directory leaves they belong to; a reader
that styles by no attribute need request none of them. The profile is not a
standardized GeoParquet extension. Compatibility has been exercised with
PyArrow, DuckDB, and the reference reader, which is built on hyparquet.

LODs, keys, boundary copies, hosts and declared types are those of
[SPEC.md](SPEC.md#terms); the key, its curve and `key.depth` are defined in
[Layout](SPEC.md#layout) 1. _Overview pages_ are the pages of an LOD
column. A _point LOD_ has the `geometry_type` `Point`, and a _shape LOD_
`MultiLineString` or `MultiPolygon`. Attributes are counted in the order of
`lod_columns.attributes`, and LODs in the order of the members of
`lod_columns.lods`.

## File layout

```text
PAR1
LODIDX01 | root_length:u32le | gzip(root JSON) | zero padding to byte 16384
column chunks, physically grouped by column, then logical row group
standard Parquet offset indexes, then column indexes, each by row group
gzip directory nodes: leaves, each level-one node's followed by its slot block, and optional branches
standard Parquet footer | footer_length:u32le | PAR1
```

The eight bytes from byte 4 hold the magic `LODIDX01`, whatever the profile version.
`root_length` is the length of the gzip root, from 1 to 16,368, so the root
ends by byte 16,384. The [layout figure](../docs/layout.svg) draws this
order and the reads of one overview tile. The file has three kinds of
directory:

| Directory                                             | Keyed by                                                          | Leaf                                                                                 | Attribute slots |
| ----------------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------ | --------------- |
| [LOD directory](#directory-nodes), per LOD            | Hilbert cell at the LOD's finest zoom                             | `[0, cells, spans, gaps, lengths, rows, counts, fences, nulls]`, an entry per page   | yes             |
| [Row directory](#row-directories), per indexed column | global row                                                        | `[0, gaps, lengths, rows, counts]`, an entry per page                                | no              |
| [Primary directory](#primary-directory)               | Hilbert cell at the finest LOD's zoom, with a box per run of rows | `[0, wests, souths, widths, heights, gaps, lengths, rows, counts]`, an entry per run | yes             |

A _global row_ is a row's file row index. A page's byte range, in every
directory as in an offset index, covers its page header and its data.

The footer retains the original row groups, columns, schema, statistics, and
GeoParquet metadata, with relocated offsets and updated physical sizes.
`lod_spatial_index` in its key/value metadata advertises the profile version
and bootstrap location, `{"version":4,"offset":4,"length":16380}`. The root
states the same version. A reader that opens the file through the root
rejects a root of any other version, and one that opens it through the
footer rejects any other advertised version, before it reads a value; the
validator rejects a file where the two differ, or that has the magic
without the advertisement or the other way round. The reference writer
copies primary geometry and source attribute chunks byte for byte. It
re-encodes LOD chunks in the original row order, with the same nullable
binary schema, compressed with zstd, the codec the root's `codecs` then
names, and with page breaks at the LOD's finest tile grid. Every LOD page
is a v1 data page (a `DATA_PAGE` header) of PLAIN values with RLE/bit-packed
hybrid definition levels, and LOD chunks have no dictionary page, so each
page decodes on its own. Multiple pages may serve a dense tile, and a
row-group boundary can split a tile. The reference writer aims a page at
2,048 non-null values, up to 262,144 rows, and 64 KiB uncompressed by
default; write batches and single large values may exceed that. Runs of
entirely null tiles are encoded together and omitted from the spatial
directory; standard offset indexes still describe every page.

## Attribute pages

A file with attributes holds them in attribute columns at every LOD
([Layout](SPEC.md#layout) 5): the profile rejects a file whose
`attribute_columns.lods` leaves an LOD out. An LOD's attribute column chunks
sit in the file by column, as every chunk does, and are re-encoded with page
breaks at the overview pages of the same row group's LOD chunk; their values
lead those pages. Among the rows of an overview page, those the LOD shows
are the rows whose packed value holds a geometry of its own: every non-null
value of a point LOD, and every non-null value of a shape LOD whose leading
varint, its count of parts, decodes to a number other than zero, however
many bytes, up to ten, that varint takes. A row that only hosts copies
counts no parts. The attribute's value for the i-th of them, counted from
zero, is on the page's i-th row, null where the row has none, and every row
of the page past as many as it shows is null.
[Design alternatives](../docs/design-alternatives.md#what-attribute-columns-cost)
compares this placement with a value on its own row.

An overview page showing a row with a value of the attribute has an
attribute page holding exactly its rows, and each maximal run of
consecutive overview pages of the row group showing no row with one is a
single attribute page, of nulls, holding the run's rows. Each is a v1 data
page with RLE/bit-packed hybrid definition levels and no dictionary, of
PLAIN values, or BYTE_STREAM_SPLIT ones in a FLOAT or DOUBLE column, the two
types every reader of that encoding decodes (the reference writer keeps
whichever is smaller). All attribute column chunks share one codec, the
root's `attribute_codec`. The attribute columns are not in `column_index`,
and a reader decodes their pages without the footer: the attribute's
declared type gives the Parquet type ([Layout](SPEC.md#layout) 5), there
are no repetition levels, and the definition levels, of maximum 1, give a
value or a null per row.

The column remains an ordinary nullable Parquet column, whose values a
reader matches to rows through the LOD's pages. Read as a table it pairs
each value with a row the value does not describe, so
[analysis readers](SPEC.md#analysis-readers) leave it out. A reader MUST
reject an attribute page it reads that holds a value past as many rows as
its overview page shows. A tile styled by an attribute therefore reads, in
the same request round, one attribute page beside each of its overview
pages that holds a value of it, and nothing beside the others.

Every column chunk remains contiguous; pages from different chunks are not
interleaved. A tile's data is one contiguous range of its LOD column, so a
cold tile normally costs one directory read and one data read; row-group and
directory boundaries can add reads.

## Bootstrap

The compressed root is bounded by the first 16 KiB and is a JSON object:

- `version: 4`, `file_bytes`: format and full file length checks. A reader
  rejects any other version.
- `footer_bytes`: the length of the standard footer's metadata, so a reader
  fetches the footer and its trailer in one request.
- `lod`, `primary`: a copy of the `lod_columns` metadata and the primary
  column's name. The copy may omit attribute summaries
  ([Attribute summaries](SPEC.md#attribute-summaries)). The reference writer
  adds summaries only up to 4 KiB of the gzip root, leaving out the largest
  first, and makes room for them by branching row directories alone, so a
  summary never moves a node of an LOD directory or of the primary
  directory out of the root.
- `bounds`: the map extent, `[west, south, east, north]` in degrees.
- `columns`: the names of the scalar (non-nested) top-level columns other
  than the primary geometry, including the key column, so a map can
  initialize without another reader open.
- `codecs`: LOD name to its Parquet compression codec. Every codec in the
  root is named as in Parquet's `CompressionCodec` enum, such as `"ZSTD"`.
- `attribute_codec`: the Parquet compression codec of every attribute
  column chunk, present if and only if the file has attributes.
- `attribute_slots`: an array with an entry per tree, each LOD's in order
  and then the primary directory's, the size in bytes of the
  [attribute slots](#attribute-slots) of its leaves, present if and only if
  the file has attributes.
- `directories`: LOD name to the top node of its directory, at level one or
  above.
- `column_index`: the indexed columns, what decodes their pages, and their
  [row directories](#row-directories).
- `primary_index`: `{directory}`, the top node of the
  [primary directory](#primary-directory).

An illustrative root for the building file of the
[metadata example](SPEC.md#example), 4,585,929 rows, with the same two LODs
shown, `lod` cut short and `schema` left out; each top node holds one or two
leaves, and the byte offsets and sizes are made up but consistent:

```json
{
  "version": 4,
  "file_bytes": 812345678,
  "footer_bytes": 48211,
  "lod": { "version": "0.2.0", "column": "lod" },
  "primary": "geometry",
  "bounds": [-105.11, 39.61, -104.6, 39.92],
  "columns": ["hilbert", "height", "class"],
  "codecs": { "f8": "ZSTD", "f13": "ZSTD" },
  "attribute_codec": "ZSTD",
  "attribute_slots": [412, 1630, 2214],
  "directories": {
    "f8": [1, [40210], [3], [790112004], [2817]],
    "f13": [1, [10293760, 1382], [1381, 1022], [790115645, 0], [52113, 50877]]
  },
  "column_index": {
    "columns": ["hilbert", "height", "class", "geometry"],
    "codecs": ["ZSTD", "ZSTD", "ZSTD", "ZSTD"],
    "schema": "...",
    "directories": [
      [1, [0], [4585928], [790355400], [5120]],
      [1, [0], [4585928], [790360520], [4911]],
      [1, [0], [4585928], [790365431], [3870]],
      [1, [0, 2293000], [2292999, 2292928], [790369301, 0], [30144, 29870]]
    ]
  },
  "primary_index": {
    "directory": [1, [0, 1090519040], [1090519039, 3204448255], [790225155, 0], [61377, 60012]]
  }
}
```

## Directory nodes

Each LOD's directory is a tree over its pages in key order. The root holds the
top node; the nodes below are gzip JSON. Every node is a JSON array of its
level and parallel arrays with one value per entry:

```text
[level, cells, spans, gaps, lengths]                                level > 0
[0, cells, spans, gaps, lengths, rows, counts, fences, nulls]       a leaf
```

A leaf's entries are pages, and the leaves together list each page of the
LOD's column that holds a non-null value once, in row order; the entries of
a node at level `L > 0` are nodes
at level `L - 1`, so the entries of a _level-one node_ are leaves. No level
exceeds 32. Positions are delta coded against the previous entry, and the
first entry's against zero:

- `cells`: the entry's minimum cell minus the previous entry's minimum
  cell.
- `spans`: its maximum cell minus its minimum cell.
- `gaps`: its byte offset minus the previous entry's end, its offset plus
  its length.
- `lengths`: its compressed length in bytes.
- `rows`: the page's first global row minus the previous page's end row,
  its first row plus its row count.
- `counts`: the page's rows.
- `fences`: an array per page of the page's fences after the implied first
  `[minimum cell, 0]`, flat as `[cell, row, cell, row, ...]`, each pair
  minus the pair before. A fence marks the first row, counted within the
  page, of each run of rows in one cell.
- `nulls`: the page's trailing rows whose key is null.

`key.depth` is at most 26 ([Layout](SPEC.md#layout) 1), so every key is an
exact JavaScript integer. Cells are Hilbert cells at
`z = min(key.depth, finest zoom of the LOD)`: key
`k` lies in cell `floor(k / 4^(key.depth - z))`, and a null key counts as cell
`4^z`, past every other, so a page's run of null keys has a fence of that
cell. A page's minimum and maximum cell are those of its first and last
rows with a key. Entries are in key order: each entry's minimum cell
is at least the previous entry's maximum. A node's minimum and maximum cell
are its first entry's minimum and its last entry's maximum, and every node
below the top is located by exactly one entry, which gives its byte range and
those two cells. An entry with cells `lo..hi` stands for the keys from
`lo * 4^(key.depth - z)` to `(hi + 1) * 4^(key.depth - z) - 1`. Every tile
served from the LOD, at its zooms or coarser, is a whole number of cells, so
these bounds select the same entries exact key bounds would.

Page fences enforce exact tile membership without fetching the key column;
tile-aligned pages have only the implied fence. Rows past `counts - nulls`
have null keys: they remain in the analytical table and have null LODs. The
reference writer puts 1,024 pages in a leaf and, while the root would exceed
the bootstrap, adds a level of branches of 64 entries to the tree whose top
node is largest, branching row directories first, since no overview tile
reads them. It fits the root first as it would be without the attributes'
metadata, codec and slot sizes, so the trees branch as in the same file
without attributes, except where the slot blocks change which trees must
branch; those it branches before the rest.

## Attribute slots

The leaves under one level-one node of an LOD directory or of the primary
directory, in entry order, are contiguous in the file: each starts where the
previous one ends. In a file with attributes they are followed immediately
by the node's _slot block_: for each attribute in order, one slot
per leaf of the node, in leaf order, each holding
that attribute's attribute leaf for the leaf:

```text
length:u32le | attribute:u32le | leaf:u64le | gzip(attribute leaf JSON) | zero padding
```

Every slot of one tree has the same size, the tree's entry in
`attribute_slots`: 16 plus the length of the tree's largest gzip attribute
leaf. `length` is the gzip attribute leaf's and MUST be positive and at most
the slot size minus 16, `attribute` MUST be the position of the slot's
attribute among the attributes, `leaf` MUST be the byte
offset in the file of the directory leaf the slot belongs to, and the
padding MUST be zeros. A reader rejects a slot that breaks any of these, so
reading a slot for the wrong leaf, tree or attribute raises an error and the
reader does not use its pages in place of the right slot's. Row directory
leaves and the nodes above the leaves have no slots, and no byte of a
directory node lies in a slot block.

For the leaf at byte `leaf` and position `j` among the `n` entries of its
level-one node in tree `t`, whose last leaf ends at byte `end`, the slot of
the attribute at position `a` among the attributes is the
`attribute_slots[t]` bytes from `end + (a * n + j) * attribute_slots[t]`,
framed with `a` and `leaf`. All of these follow from the level-one node,
which a reader holds when it reaches the leaf, so it fetches a leaf and the
slots of the attributes a style uses in the same round, and a styled tile
reads in as many rounds as the same tile without the style, for any number
of attributes. The slots of one attribute for consecutive leaves of
a node are adjacent, so a reader reaching several of those leaves reads
their slots as one range.

A reader that styles by no attribute need name no slot byte in its
requests, and the reference reader names none. The leaves under one
level-one node are laid out as in the same source written without
attributes. A slot block lies between the leaf runs of consecutive
level-one nodes, so where one view reaches the leaves of two of them, a
source that coalesces nearby ranges may fetch a small slot block as
filler, or make one more request than without attributes.

An attribute leaf beside an LOD leaf lists, beside each page the leaf lists,
one each and in the same order, the page of the LOD's column of the
attribute holding the same rows, by its byte range:

```text
[0, gaps, lengths]
```

with each gap counted from the end of the previous page, the first from
zero. Its page count MUST equal the leaf's, and each of its entries with a
positive length lists the attribute page holding exactly its overview
page's rows. What a length of 0 means depends on where the entry is:

- In an attribute leaf beside an LOD leaf, the entry is _empty_: the
  attribute is null for every row its overview page shows, and that page
  has no attribute page of its own. An empty entry occupies no bytes: its
  gap MUST be 0, and the next entry's gap counts from where the entry
  before it ends. An entry MUST be empty if and only if its overview page
  holds no value of the attribute.
- In a primary leaf, it marks a run in the previous entry's page
  ([Primary directory](#primary-directory)).
- Anywhere else it MUST NOT occur: an entry of an LOD leaf, of the nodes
  above the leaves, of a row directory or of an attribute leaf beside a
  primary leaf MUST have a positive length.

An attribute leaf beside a
primary leaf has the form of a row directory leaf,
`[0, gaps, lengths, rows, counts]` ([Row directories](#row-directories)),
and lists the pages of the attribute's source column holding a row of the
leaf's runs, in row order, with rows that may skip between them.

## Lookup

To read a tile, descend from the LOD's top node. In every node, take the
entries whose cell bounds intersect the tile's key interval. In the top
node, and in each node such an extra entry leads to, also take the first
entry whose maximum reaches the interval start, or the last entry if none
does: that path ends at the page holding the tile's host
([Layout](SPEC.md#layout) 1). Read consecutive pages together. Decode each
page with the root's codec for the LOD and the required-struct/nullable-binary
schema, scanning its definition-level runs to skip null rows. A page's own
rows for the tile are those of its fence runs whose cell lies in the tile,
up to its `counts - nulls`. In the host's page, the host is the first row
of the first fence whose cell is at or past the tile's first cell, when
that row has a key, and otherwise the page's last row with a key; keep its
copies tagged with the requested tile. Global rows are the feature ids.

For each attribute a style uses, load its slots for the leaves reached along
with them, and read, with the overview pages, the attribute page beside
each overview page holding the tile's own rows, none beside an empty entry.
An own feature's value is on the attribute page's row at the feature's
position, counted from zero, among the rows its overview page shows
([Attribute pages](#attribute-pages)); it is null where that row is null or
the entry is empty. A copy's value is the one it packs.

## Row directories

A flat column's values for given rows are located by the column's own
directory, keyed by row. A column is _indexed_ when it is a flat (non-nested,
non-repeated) top-level column whose chunk in every row group has an offset
index and no dictionary page, with one codec across row groups; the primary
geometry must be. Every flat column the reference writer writes is indexed.
The root's `column_index` holds:

- `columns`: every indexed column, in schema order, and no other.
- `codecs`: each column's Parquet codec, an array parallel to `columns`.
- `schema`: base64 of a Thrift `FileMetaData`, in the compact protocol as a
  footer is, with the footer's `version`, a schema of the root element,
  whose `num_children` is the number of `columns`, then the element of each
  column in `columns`, a `num_rows` of 0 and no row groups. With `codecs`
  it decodes their pages without the footer.
- `directories`: each column's top node, at level one or above, an array
  parallel to `columns`.

A row directory is a tree over its column's pages in row order. A leaf lists
consecutive pages, the first counted from zero:

```text
[0, gaps, lengths, rows, counts]
```

- `gaps`: the page's byte offset minus the previous page's end.
- `lengths`: its compressed length in bytes.
- `rows`: its first global row minus the previous page's end row; 0 after
  the first, as a column's pages hold its rows back to back.
- `counts`: its rows.

The nodes above the leaves are directory nodes as above,
`[level, cells, spans, gaps, lengths]`, whose cells are global rows: an
entry's minimum and maximum are the first and last rows of the node it
locates. Every page of the column, data pages only, is listed once, in row
order, with the byte range and rows its offset index gives it, so the leaves
together hold the rows from 0 to the file's last. The reference writer puts
1,024 pages in a leaf.

To read rows of an indexed column, descend from its top node into every entry
whose rows meet a requested row, read those pages, adjacent pages together,
and decode each with the column's codec and schema element. A page is any
data page but a dictionary-encoded one, of exactly the rows its entry gives
it, and its header counts one value, null or not, per row: a v1 header's
`num_values` is the page's rows, a v2 header's `num_values` and `num_rows`
both are, and a v2 header's `num_nulls` is at most that. Other columns are
read through the footer.

A tile's own rows are known once its overview pages are: they are the rows
of the fences, among the selected pages, whose cell lies in the tile, up to
each page's `counts - nulls`. A reader styling a tile by a source column
that is no attribute can therefore fetch that column's pages for those rows
alongside the overview pages, and after decoding read only the rows of the
tile's boundary copies, which belong to features keyed elsewhere.

## Primary directory

Past the finest LOD the reader draws the primary geometry itself, which no
overview copies. Its pages, which the reference writer copies byte for byte,
are located by a directory routed by key, as the LOD directories are, whose leaves
list runs of geometry rows with the box of each. A feature reaching into a
tile from outside it is found by its box, so the primary geometry needs no
boundary copies. The root's `primary_index` holds `directory`, the top node,
at level one or above. The primary geometry decodes with its codec and
schema element in `column_index`, and the attribute leaves in the slots of
the primary leaves locate the pages of the attributes' source columns, so a
tile reads them in the same request round as its geometry.

The directory uses two grids. Its nodes are keyed by _Hilbert cells_ at
`z = min(key.depth, finest zoom)`, the finest LOD's. The nodes above its
leaves are directory nodes as above, `[level, cells, spans, gaps, lengths]`,
and the leaves' Hilbert cells, in order, are every Hilbert cell at `z` from
0 to `4^z - 1`, each in one leaf. A leaf's _region_ is its Hilbert cells'
tiles at zoom `z`.

Boxes are on the second grid, whole _degree cells_ of 2^-12 degrees, about
27 m of latitude: a longitude `x` lies in degree column
`floor((x + 180) * 4096)` and a latitude `y` in degree row
`floor((y + 90) * 4096)`, computed in IEEE double precision, for a
covering value from its float32. A row's box is the degree cells of its
covering's minimum and maximum, inclusive, so it contains the covering. A
row has an extent when its four covering values are present and finite with
each minimum at most its maximum; a row whose geometry has no finite bounds
([Layout](SPEC.md#layout) 2) has a null covering and none.

A tile's degree cells are those from its west and south edges to its east
and north edges, inclusive. Edge `t` at zoom `z`, for `t` from 0 to `2^z`,
lies:

- as a column edge, on degree column `(t * 360 * 4096) >> z`, in integers;
- as a row edge, counted from the north, on degree row 737280 for `t = 0`,
  the north outer edge, 0 for `t = 2^z`, the south one, and otherwise
  `floor(4096 * (φ + 90))`, where
  `φ = degrees(atan(sinh(π * (1 - 2 * t / 2^z))))`.

Tile column `t` spans the degree columns from edge `t` to edge `t + 1`, and
tile row `t` the degree rows from edge `t + 1` up to edge `t`, so
neighbouring tiles share the column or row of their common edge. This
definition, computed in IEEE double precision, is the reference;
[`_layout.py`](../python/tiled_geoparquet/_layout.py) implements it as
`tile_edges`. A box reaches a tile, or a region, when it shares a degree
cell with it.

A leaf is a JSON array of level 0 and parallel arrays with one value per
entry, the first entry's values against zero:

```text
[0, wests, souths, widths, heights, gaps, lengths, rows, counts]
```

Each entry is a run of one geometry page's rows, in row order; a page's runs
are consecutive entries holding all its rows.

- `wests`, `souths`: the run's box's minimum degree column and row minus the
  previous entry's.
- `widths`, `heights`: its maximum degree column and row minus its minimum.
- `gaps`, `lengths`: its page's byte offset minus the end of the previous
  entry's page, and its page's compressed length; both 0 when its page is
  the previous entry's, and then its `rows` is 0 too, as the run starts
  where the previous one ends.
- `rows`, `counts`: its first row minus the previous entry's end row, and its
  rows.

A run's box is the union of the boxes of its rows with an extent, and it
holds at least one such row; its rows without an extent are in it too. A
page with no row with an extent is in no leaf. A leaf MUST list every page
holding a row whose box reaches the leaf's region under these edges, and a
page's runs MUST be the same in every leaf that lists it. When the Hilbert
curve leaves the data and re-enters it far away, one page can hold rows of
distant places; its runs
keep the empty space between them out of the lookup. The reference writer
splits a page's rows into up to four runs where that shrinks the area their
boxes cover to 70% or less, measured in squares of 32 by 32 degree cells.
It ends a leaf after about 1,024 pages, before the coarsest aligned Hilbert
cell among those of its last half of pages, so a leaf's region is a few
large tiles: a tile past the finest LOD lies in one leaf, and its buffer
seldom reaches another.

To read the rows whose bbox intersects a WGS84 query box, such as an MVT
tile's bounds with their buffer, descend from the top node into every entry
whose Hilbert cells hold a tile at zoom `z` sharing a point with the query.
The reference reader finds those tiles at the finest zoom up to `z` at
which the tiles holding the query's corners, latitudes clamped to the
Mercator limit, span at most two columns and two rows. In each leaf
reached, take the runs whose boxes meet the query's box, the degree cells
of its corners as above. This finds every row it should: a row whose
covering intersects the query shares a point with it, the row's box reaches
the tile holding that point, so that tile's leaf lists the row's page, and
the row's run is taken. Read each page once, adjacent pages together.
Decode each page as a row directory's page, of exactly its runs' rows. Keep
the rows of the taken runs whose geometry is present and whose bbox
intersects the query: the reference reader takes it from the WKB, rounded
outward to float32, which [Layout](SPEC.md#layout) 2 makes the covering, so
it keeps the rows the covering would. Alongside the geometry, read the
pages of each needed attribute that the attribute leaves in the slots of
the same leaves locate over the taken runs' rows, loaded with the leaves,
and the pages of any other indexed column over them from its row
directory. A source column's value is cast to the declared type, a float
rounded to it.

## Analytical access and publishing

Row reads of indexed columns use the row directories; reads of other
columns, nested ones included, open the normal Parquet footer lazily. The
standard page indexes describe every page, so ordinary Parquet readers see an
ordinary file, and a row group's offset indexes are adjacent, so a footer
read across columns fetches them in one request. The directories are derived
from the final footer, which stays authoritative; the validator checks they
agree ([Validation](#validation)).

Publish files immutably: the profile is
specific to one file write, and ordinary Parquet writers need not preserve it.
The reference `write()` builds the layout as its final step, writes to
temporary files, and publishes only after the completed footer is readable.
Its layout pass rejects encrypted or external chunks, bloom filters and legacy
index pages.

The reference reader's caching, worker pool, and cancellation behaviour are
described in the [reader guide](../js/README.md#reader-behaviour).

## Validation

The reference validator ([Validation](SPEC.md#validation)) checks a file
with this index against the rules above, its footer and its keys; running
it is described in the [writer guide](../docs/usage.md#validation). Quick
mode checks only that the footer and the root state the same version and
that the root's copy of the metadata matches the footer's. Full mode checks
every directory, slot and indexed page. A file without the index gets the
packed-value and offset-index checks.
