---
title: Point order in polygons
permalink: /Point_order_in_polygons/
---

For some [functions](/Operators_and_functions "wikilink") (like
[union_polygon](/Union_polygon_(dissolve) "wikilink")) the sequence
order of points in a [polygon](/polygon "wikilink") matters.

## rules

The following rules apply to the sequence of points in a
[polygon](/polygon "wikilink"):

1.  outer rings need to be configured clock wise
2.  inner rings (lakes) are configured counter clock wise
3.  the first and the last point need to have the same coordinate

If the sequence of points is configured manually and used in the
[sequence2points](/sequence2points "wikilink"), always configure the
correct sequence, although for the map and functions like
[point_in_polygon](/point_in_polygon "wikilink") an incorrect sequence
might not matter.

## validation

A way to test if the correct sequence is configured is by requesting the
area of the [polygon](/polygon "wikilink") with the
[area](/area "wikilink") function.

A positive value indicates a correct sequence, a negative value
indicates the points are configured in the incorrect sequence