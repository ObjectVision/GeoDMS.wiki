[GEOS (Geometry Engine, Open Source)](https://libgeos.org/) is a C/C++ geometry library, developed as a port of the Java [JTS Topology Suite](https://locationtech.github.io/jts/). It implements the OGC Simple Features geometry model and is also used by, among others, QGIS, PostGIS and Shapely. In the GeoDMS, GEOS is used alongside the [[cgal]], [[boost geometry|boost-polygon]] and [[boost polygon]] libraries for geometric functions (functions with the *geos_* prefix).

GEOS-based operators in the GeoDMS perform their calculations on double precision (float64) coordinates. The element-by-element set operations, the buffers and the simplify operators take every point type; the clean, dissolve, split, overlay, connectivity and Minkowski operators take dpoint only. Unlike the [[boost polygon]] operators, coordinates do not need to be cast to integer values first. For most polygon operations, the *geos_* operators are the recommended choice, as they combine good performance with reliable results.

## operators

Element-by-element set operations on two polygon data items:

- [[geos_intersect]] - *element-wise intersection of two polygon arrays; also applied by the `*` operator to fpoint and dpoint polygons*
- [[geos_union]] - *element-wise union of two polygon arrays; also applied by the `+` operator to fpoint and dpoint polygons*
- [[geos_difference]] - *element-wise difference of two polygon arrays (A minus B); also applied by the `-` operator to fpoint and dpoint polygons*
- [[geos_xor]] - *element-wise symmetric difference of two polygon arrays; also applied by the `^` operator to fpoint and dpoint polygons*

Cleaning, dissolving and splitting:

- [[geos_polygon]] - *clean and validate polygon geometry*
- [[geos_union_polygon]] - *dissolve all polygons into one, optionally grouped by a partition attribute*
- [[geos_split_polygon]] - *split multi-polygons into individual single-polygon parts, each as a separate domain entry*
- [[geos_split_union_polygon]] - *dissolve polygons (optionally grouped by attribute), then split into individual parts*

Overlay and connectivity:

- [[geos_overlay_polygon]] - *spatial overlay between two polygon datasets, producing all intersecting pairs with their intersection geometry*
- [[geos_polygon_connectivity]] - *find all pairs of adjacent or overlapping polygons*

Buffers:

- [[geos_buffer]] - *generic buffer operator that dispatches on the [[composition]] (polygon, arc or multipoint) of its first argument*
- [[geos_buffer_point]] - *creates a buffer polygon around each point*
- [[geos_buffer_multi_point]] - *creates a buffer polygon around each coordinate of a multipoint data item*
- [[geos_buffer_linestring]] - *creates a buffer polygon around each arc (linestring)*
- [[geos_buffer_multi_polygon]] - *creates a buffer polygon for each multi polygon*

Simplification:

- [[geos_simplify_linestring]] - *simplify the geometry of an arc (linestring)*
- [[geos_simplify_multi_polygon]] - *simplify the geometry of a multi polygon*

## invalid polygons

GEOS computes with polygons that are valid in the sense of the OGC Simple Features standard: no ring crosses or touches itself, every hole lies inside its shell, and shells do not overlap. When a *geos_* operator meets a polygon that is not valid, it repairs that polygon first. The repair keeps the structure of the rings: each outer ring is repaired as a shell, each inner ring as a hole, and the holes are subtracted from the shells. An outer ring that crosses itself, such as a bow tie, keeps all its lobes; a hole that sticks out of its shell takes out only the part inside the shell; shells that overlap are merged. So a repaired polygon never covers more than its outer rings, and never what its holes take out. Which rings are outer rings and which are holes follows from their orientation, as [what the readers accept](Point-order-in-polygons#what-the-readers-accept) describes. This is the structure method of GEOS, the one that Shapely calls `make_valid(g, method='structure')` and PostGIS `ST_MakeValid(g, 'method=structure')`.

The operators that repair are the element-by-element operators [[geos_intersect]], [[geos_union]], [[geos_difference]] and [[geos_xor]], with the `*`, `+`, `-` and `^` operators on fpoint and dpoint polygons; [[geos_polygon]], [[geos_split_polygon]], [[geos_union_polygon]] and [[geos_split_union_polygon]], also for a result that has only one polygon; [[geos_overlay_polygon]] and [[geos_polygon_connectivity]]; and [[fix_polygon]]. A result of one of these operators that comes out invalid is repaired in the same way. The *bg_* operators use the same repair for an operand that Boost.Geometry does not accept.

Each repair is reported as a warning that says what GEOS found wrong first, and where, for instance:

```
GEOS repairs an invalid polygon: "Ring Self-intersection" at (148197.590000, 470487.000000).
```

The repair gives a valid polygon by construction. Should it not, the operation stops with an error that starts with *GEOS could not repair an invalid polygon* and says what is still wrong, instead of going on with a shape that nothing guarantees.

The [[dms polygon operators]] need no repair: they read the rings of any polygon under the even-odd rule.

## relation to the bg_, bp_ and cgal_ families

The GeoDMS offers geometric operations in five families, recognizable by the prefix of the function name:

- *geos_*: GEOS, double precision coordinates, recommended for most use cases
- *bg_*: [[boost geometry|boost-polygon]], floating point coordinates
- *bp_*: [[boost polygon]], integer coordinates only
- *cgal_*: [[cgal]], exact predicates and constructions, for cases where maximum numerical precision is required
- *dms_*: implemented by GeoDMS itself, for input that is not valid, see [[dms polygon operators]]

For new model configurations the *geos_* operators are advised over their *bg_* equivalents. See [[polygon operators]] for the operators of all families side by side.

## since version

Most *geos_* operators since 14.0; [[geos_buffer_multi_polygon]] since 18, [[geos_buffer]] since 20.2.0, and the `^` operator on fpoint and dpoint polygons since 20.29.0.

## see also

- [[polygon operators]] - overview of all polygon operators
- [GEOS](https://libgeos.org/) - the GEOS project website
- [[cgal]] - CGAL library
- [[boost polygon]] - Boost Polygon and Boost Geometry libraries
