*[[Geometric functions]] arc_length*

## syntax

- arc_length(*arc_poly_dataitem*, *valuesunit of coordinate system*)

## definition

arc_length(*arc_poly_dataitem*, *valuesunit*) calculates the **length** of an [[arc]] or the **outline** of a [[polygon]] [[data item]] *arc_poly_dataitem*.

The resulting [[values unit]] is configured as second [[argument]]. This gives an interpretation to the resulting values. It does not convert them. For example, if the coordinate system is in meters, then the resulting output is in meters, but you should also configure it to be interpreted as meters. If you want kilometers as output, you'll have to manually convert it to km.

Furthermore, note that multi-linestrings are sequences of points that contain <null> values as separators between linestrings and that arc-length returns <null> for any point sequence that contains one or more <null> values. For multi-linestrings, use the function [[mls_length]].

## description

The definition of the **outline** of a polygon is only equal to the [perimeter](https://en.wikipedia.org/wiki/Perimeter) if the polygon has no islands and lakes.

In case a polygon consists of multiple rings, the outline also contains the artificial lines needed to relate the rings, see [[polygon]] data model.

If you want to calculate the [[perimeter]], use a [[split_polygon]] function first to make different polygons for all exterior rings (the outline of the lakes are still a part of the calculated arc_length).

## applies to

- arc or polygon data item *arc_poly_dataitem* with fpoint or dpoint [[value type]] and [[composition type|composition]] arc or polygon.

## example

```
attribute<meter> road_length (Road) := arc_length(road/geometry, meter);
```

|road/geometry                                       |road_length|
|----------------------------------------------------|----------:|
|{2: xy(112631; 399246) xy(111866; 398599)}                |1001.92    |
|{3: xy(111866; 398599) xy(111924; 399495) xy(111524; 401801)}|3238.31    |
|{2: xy(114921; 401529) xy(114823; 398584)}                |2946.63    |

*domain Road, nr of rows = 3*