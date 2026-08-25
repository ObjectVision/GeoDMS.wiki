For some [[functions|Operators and functions]] (like [[union_polygon|Union_polygon (dissolve)]]) the sequence order of points in a [[polygon]] matters.

## rules

The following rules apply to the sequence of points in a [[polygon]]:

1.  outer rings need to be configured clock wise
2.  inner rings (lakes) are configured counter clock wise
3.  the first and the last point need to have the same coordinate

If the sequence of points is configured manually and used in the [[sequence2points]], always configure the correct sequence, although for the map and functions like [[point_in_polygon]] an incorrect sequence might not matter.

## multi-polygons

A multi-polygon lives in the same single point sequence. Each ring is written closed, one after
the other, and the reader recognises a new ring when a point repeats the ring's own first point.
After the rings of a polygon, the sequence walks back to where it came from with **backtrack
points**, so that the whole sequence starts and ends at the very first point:

```
outer(closed) hole0(closed) hole1(closed) hole0[0] outer[0]      // one polygon with two holes
A(closed) B(closed) C(closed) B[0] A[0]                          // three separate polygons
```

Which polygon a hole belongs to follows from this order: an inner ring belongs to the outer ring
that precedes it, not to the multi-polygon as a whole. That distinction matters whenever a
polygon is nested inside another polygon's hole — a shed on a courtyard enclosed by a building
block, for instance.

## validation

Use [[has_correct_winding]]: it is True only when every ring's orientation agrees with its nesting,
no ring collapsed, and the geometry is topologically valid.

```
attribute<bool> winding_ok (district) := has_correct_winding(district/geometry);
```

The older test was to request the [[area]] of the [[polygon]] and check its sign: positive means a
correct sequence, negative means the points are in the wrong order. That still works for a feature
whose rings are **all** flipped, but it is not sufficient. `area` is a single signed sum over the
whole sequence, so a feature where only the lake is flipped comes out too *large* rather than
negative and passes the test unnoticed.

## repairing the point order

Which operator to reach for depends on what is wrong:

| symptom | operator |
|---|---|
| every ring of the feature is flipped, e.g. a source in latitude/longitude order | [[reverse_polygon]] |
| some rings flipped and others not; islands in lakes ending up as the wrong role | [[fix_winding_order]] |
| self-intersecting rings, holes outside their shell, overlapping outer rings | [[fix_polygon]] |

[[reverse_polygon]] and [[fix_winding_order]] never move a vertex, so they are safe to apply to a
whole layer. [[fix_polygon]] does move coordinates, because repairing a self-intersection means
introducing the intersection point.

Note that reversing the *whole* point sequence of a multi-polygon - for instance with
[[sequence2points]], [[reverse]] and [[points2sequence]] - does not work: it destroys the ring
structure described above, because the reader recognises a new ring where a point repeats the
ring's own first point. [[reverse_polygon]] reverses each ring in place instead, which leaves every
delimiter and backtrack point untouched.