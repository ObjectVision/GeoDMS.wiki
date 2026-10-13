Back to [[Geometric functions]] and [[polygon operators]]

----

The `dms_` operators are the polygon set operations that GeoDMS implements itself, as a snap rounding sweep, next to the four geometry libraries ([[geos|Geos]], [[boost geometry|boost-polygon]], [[boost polygon]] and [[cgal]]). They differ from those in the one respect that matters when the data is not perfect: **they accept polygons that are not valid**. Rings may cross themselves, touch themselves, overlap each other, touch each other or fail to close, and an optional grid size merges vertices and slivers that are too close to be meant apart.

**Since GeoDMS 20.20.0.**

## the operators

Element by element, on two polygon arrays:

- [[dms_intersect]] - *element-wise intersection*
- [[dms_union]] - *element-wise union*
- [[dms_difference]] - *element-wise difference (A minus B)*
- [[dms_xor]] - *element-wise symmetric difference*

Each takes two polygon [[data items|data item]] of the same [[value type]] and [[values unit]], over the same [[domain unit]] or with one of them a [[parameter]], and each takes an optional third argument, the grid size.

Cleaning, dissolving and splitting:

- [[dms_polygon]] - *read each element under the even-odd rule and write it back as a valid polygon*
- [[dms_union_polygon]] - *dissolve all polygons into one, optionally grouped by a partition attribute*
- [[dms_split_polygon]] - *split multi-polygons into their single polygons, each a separate domain entry*
- [[dms_split_union_polygon]] - *dissolve, then split into single polygons*
- [[dms_split_convex_polygon]] - *split each polygon, holes included, into strictly convex parts without holes (since 20.24.0)*
- [[dms_split_convex_polygon_keilsnoeyink]] - *the same, with the minimum number of parts for polygons without holes; slower (since 20.24.0)*

**Since GeoDMS 20.24.0** [[dms_polygon]], [[dms_split_polygon]] and the two convex splits compute the polygons of a tile in parallel. Before, they used one thread per tile, so a domain of one tile, such as a table read from a GeoPackage, was cleaned or split on one thread: the 14,729 CBS buurten took 3.2 s to split into convex parts, and take 0.63 s now on 32 logical processors.

Overlay and connectivity:

- [[dms_overlay_polygon]] - *all pairs of two polygon sets, or within one, with the intersection geometry of each pair*
- [[dms_polygon_connectivity]] - *the same pairs, as relations only; with groups, one pair per pair of groups (since 20.24.0)*
- [[dms_convex_polygon_connectivity]] - *the same for convex polygons, each pair decided by an exact test instead of the sweep (since 20.24.0)*

Growing and shrinking:

- [[dms_buffer_multi_polygon]] - *grow or shrink each geometry by a distance with rounded corners, with the arguments of [[geos_buffer_multi_polygon]] and points where GEOS puts them (since 20.24.0)*
- [[dms_minkowski_sum|minkowski_sum]] - *grow each geometry by a convex kernel: the kernel as a polygon argument, or one of the four convex named shapes at a given size*
- [[dms_minkowski_difference|minkowski_difference]] - *shrink each geometry by a convex kernel; the eroding counterpart*

**Since GeoDMS 20.24.0** these three compute each element in one sweep, or a convex element without any, and the elements of a tile in parallel. The two Minkowski operators accept convex kernels only since then; the star-shaped variants `'XHV'` and `'XD'` and a kernel polygon that is not convex are refused, see condition 7 of [[minkowski_sum]].

All six polygon value types are supported throughout: [[spoint]], [[ipoint]], [[wpoint]], [[upoint]], [[fpoint]] and [[dpoint]]. That is wider than any of the libraries, where geos is dpoint-only and boost polygon integer-only.

## what an operand may look like: the even-odd rule

The [[polygon]] value of one element is a sequence of points, with the rings of a multi polygon strung together by zero-width corridors. The `dms_` operators read that sequence as one closed walk: consecutive points are line segments, and the last point is connected back to the first. Which part of the plane is then inside is decided by the **even-odd rule**:

> a point lies inside the polygon when a ray from that point to infinity crosses the boundary an odd number of times.

Three consequences a modeller can use:

- **Ring orientation does not matter on input.** A shell given counter-clockwise, a hole given clockwise, or a feature whose rings are only partly flipped, are all read the same way. This is what [[has_correct_winding]] and [[fix_winding_order]] exist for on the other families.
- **A self-intersecting ring has a defined meaning.** A ring in the shape of a bow tie is two triangles, since the middle is crossed twice. The usual definition of a valid polygon, the one the geometry libraries implement, leaves such a ring without an interior, which is why they refuse it or repair it first.
- **An unclosed ring is closed** and a corridor walked twice cancels, because a segment traversed in both directions does not change the crossing parity.

The result is always a valid polygon: clockwise shells and counter-clockwise holes, the order that [[area]] is positive for.

## the grid, and the tolerance

Every vertex of the input and every computed intersection is snapped to a grid, and that grid is the tolerance. Two vertices in the same cell become one vertex, and a sliver thinner than a cell collapses and is dropped: polygon in, polygon out, so a collapsed line or point is not part of the result.

| form | the grid | use |
|---|---|---|
| two arguments, integer coordinates | the integer grid itself | no vertex is moved and every vertex of the result is an integer point |
| two arguments, float coordinates | a power of two, the coarser of the last-place unit of the largest coordinate and the extent divided by 2^36: the extent of the element pair for the binary operators, and for a dissolve the declared range of the [[values unit]], or the extent of all the data when the unit declares none | far below the precision of geographic data, so the answer is the exact one |
| three arguments | the given grid size in coordinate units | the tolerance at which near-coincident vertices merge and slivers disappear |

The grid size of the three-argument form is a [[parameter]], one number for the whole attribute, so that two neighbours snap a shared boundary the same way. It must be positive, a whole number for integer coordinates, and coarse enough for the operands: at most 2^36 cells in either direction over their joint extent, which a finer grid is refused for by name.

A dissolve, [[dms_union_polygon]] or [[dms_split_union_polygon]], derives its grid once for the whole call rather than per element pair: from the declared range of the values unit when it has one, and from the extent of all the elements otherwise. Every element and every intermediate then lands on one lattice, so the result depends neither on the order of the elements nor on how the attribute is tiled. A values unit ranged over the whole of the Netherlands in metres gives a cell of about 8 micrometres.

## what the result looks like

- Rings carry no vertex that lies on the straight line between its neighbours, so a shared edge that disappears in a union takes its collinear corners with it.
- Shells and holes start at their lexicographically first vertex and are written in that order, so the result does not depend on the order of the operands or on where the input rings started: `dms_union(A, B)` and `dms_union(B, A)` are the same sequence, and `dms_xor(A, A)` is empty.
- An element whose result is empty is an empty sequence, not a zero-area remnant; an element with an undefined operand is undefined.

## which family to use

| | valid input required | coordinates | fault tolerance |
|---|---|---|---|
| dms_ | no | all six point types | the even-odd rule, plus a grid size as tolerance |
| geos_ | yes, repaired with MakeValid when needed | dpoint | a repair pass before the operation |
| bg_ | yes | all six point types | a repair pass through GEOS |
| bp_ | yes | integer only, below 2^25 | none |
| cgal_ | yes | all six point types | exact arithmetic, slow |

For data that is already valid, the `geos_` operators remain the first choice; they are faster and carry the full OGC operation set. Reach for `dms_` when the source is not clean, or when a tolerance is what the model needs.

## diagnostics

At minor trace level each call reports how much snapping it did, for instance:

```
dms_union: 1240 sequences; 87 crossings snapped to the grid, 0 extra noding rounds, 0 undefined results
```

The crossing count is how many intersections were moved onto the grid, the noding rounds are the passes in which that snapping created a new incidence that had to be resolved, and the last number counts the elements that came out undefined.

## what is not in this family

The infix operators `*`, `+`, `-` and `^` keep their boost polygon binding for integer coordinates ([[bp_intersect]] and its family) and their geos binding for float coordinates ([[geos_intersect]] and its family). To get the fault-tolerant reading, call the operator by name.

There is no `dms_` simplify operator, and the only `dms_` buffer is [[dms_buffer_multi_polygon]], for polygons; for points and arcs use the [[geos|Geos]] buffers, and to simplify, use the geos one, which needs valid input, after cleaning with [[dms_polygon]].

## examples

- [[Cleaning invalid polygons]] - *cleaning a source, reading a self-intersecting ring, closing slivers with a grid size, cutting a hole*
- The configurations that pin these operators ship with GeoDMS in `examples\testcases`: `oper_dms_overlay.dms` (the areas of the four operations, the algebraic identities, agreement with the `bp_` and `geos_` results), `oper_dms_overlay_types.dms` (all six point types), `oper_dms_overlay_topology.dms` (the multi polygon layout: several shells, a hole, an island in a lake, rings that touch) `oper_dms_overlay_neg1.dms` to `_neg5.dms` (the four grid refusals and the values unit check), `oper_dms_union_counts.dms` (the dissolve: overlap is union, a ring wound the wrong way adds, partitions, the grid from a ranged and from an unranged dpoint unit), `oper_dms_union_steep.dms` (a snapped steep edge, against the pairwise result), `oper_dms_crossings.dms` (the crossing sweep on its degenerate cases: several edges through one crossing, crossings on lattice points, vertical edges, collinear edges, a self-crossing ring), `oper_dms_minkowski.dms` (exact sums and erosions, a hole smaller than the kernel, kernels per element and off the origin, agreement with the `geos_` and `cgal_` results) with `oper_dms_minkowski_neg1.dms` to `_neg3.dms` (the refused kernels), `oper_dms_buffer.dms` (agreement with [[geos_buffer_multi_polygon]], vertex counts included), and `oper_dms_split_convex.dms` (the convex parts of both split operators: their counts, the minimum of the Keil-Snoeyink variant, their union, strict convexity of every corner, a hole that touches the shell, a thousand elements over three tiles).

## see also

- [[polygon operators]] - *every polygon operator, by family*
- [[Geos]], [[boost polygon]], [[cgal]] - *the library families*
- [[Mul (polygon intersection)]], [[Add (union)]], [[sub (difference)]] - *the infix operators*
