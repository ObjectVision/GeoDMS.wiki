*[[Network functions]] connect*

![](images/Connect_w240.png)

## syntax

1. connect(*point_dataitem_dest*, *point_dataitem_org*)
2. connect(*arc_polygon_dataitem*, *point_dataitem, [optional]maxSqrDist*)
3. connect(*point_dataitem*, *arc_polygon_dataitem, [optional]maxSqrDist*)

## definition

The connect function **connects nearby geometries**. It has three variants:

1. Both [[arguments|argument]] are single [[point]] [[data items|data item]] (syntax 1). This variant is used to find the nearest     *point_dataitem_dest* for each *point_dataitem_org*. The function results in a [[relation]] for the [[domain unit]] of *point_dataitem_org* towards the
 domain unit of *point_dataitem_dest*.
2. The first argument is an [[arc]] or [[polygon]], the second argument is a point data item (syntax 2). The points of *point_dataitem* are connected to the nearest arc/polygon outline of the *arc_polygon_dataitem*. Cut points are added as (intermediate) points to the *arc_polygon_dataitem*. The function results in a new domain unit with:
    - a geometry [[subitem]] containing a new [[geometry]], combining the original geometry of the *arc_polygon_dataitem* and the new connections to the *point_dataitem*.
    - an arc_rel [[subitem]] with a [[relation]] to the domain of the *arc_polygon_dataitem* ([[null]] for the new connections).

3. The first argument is a point data item, the second an arc or polygon data item (syntax 3): the arguments of variant 2 in the other order. The *point_dataitem* is then a choice set: one connection is made per arc, to the nearest of the points, instead of one connection per point to the nearest arc. The result has the same shape as in variant 2, a new domain unit with a geometry and an arc_rel subitem, but a different set of connections: the point nearest to an arc need not have that arc as its own nearest arc, and a point may serve several arcs or none.

Additionally, an optional maxSqrDist can be specified, with the squares of the maximum distance that each feature that is to be connected is allowed to look around: each point of the 2nd argument in variant 2, each arc of the 2nd argument in variant 3. Its domain unit is that of the feature it bounds, or void for a [[parameter|parameters]]. [[connect_eq]] and [[connect_ne]] take it as well.

A further argument after maxSqrDist, a minimum distance, is refused with *the minimum distance argument is not implemented*. To keep only connections beyond a minimum distance, select the results by their distance afterwards. The same holds for [[connect_info]] and [[dist_info]].

For points with unsigned coordinates (wpoint, upoint), connect, [[connect_info]] and [[dist_info]] measure the distance from the signed difference of the coordinates. An arc of unsigned points that lies exactly on the axis x = 0 or y = 0 is not found.

The figure illustrates the second variant. The dark green houses represent the *point_dataitem*, the light green lines the *arc_polygon_dataitem*. The resulting geometry subitem of the connect function is presented with the blue lines.

## description

The second variant is often used to build a [network](https://mathinsight.org/network_introduction) typology. In this variant, typically an arc connection is made with the *point_dataitem* as first point and the cut point on the *arc_polygon_dataitem* as last point.

If, in the precision of the [[value type]], several points/arcs/polygons are equally near, which of them is connected is [[not specified|Deterministic-and-unspecified-results]]: a configuration, and a test, must not depend on it, as it can differ between versions of GeoDMS. It is not necessarily the candidate with the lowest [[index number|index numbers]]: the choice follows the order in which the spatial index of the operator finds the candidates. Where the choice matters, make the candidates differ, for instance by selecting them first. The same holds for [[connect_info]], [[dist_info]], [[connect_neighbour]] and [[capacitated_connect]].

In both variants, the first argument should contain unique [[geometries|geometry]]. Use the [[unique]] function to make a domain unit with unique geometries.

The [[connect_info]] function is used in the second variant to present information on the extra connections, e.g. the distance of each connection and the coordinates of the CutPoint on the connected arc/polygon.

## applies to

-   data items *point_dataitem_org*, *point_dataitem_dest*, *arc_polygon_dataitem* and *point_dataitem* with fpoint or dpoint value type
-   data item *arc_polygon_dataitem* with [[composition type|composition]] type arc or polygon. Be aware, if you connect points to polygons, always use a [[split_polygon]] first of the polygon geometry to get rid of the connection lines in polygons between islands and lakes.

## conditions

The value type of all arguments must match.

## performance

- **Variant 1 (point-to-point)**: O(n log m) where n = number of origin points and m = number of destination points. Builds spatial index on destinations.
- **Variant 2 (point-to-arc/polygon)**: O(n log m + n * c + m log m) where n = number of points, m = number of arcs or polygons, and c = the cost of finding the nearest segment of an arc that the search yields for a point. Creates cut points and new connections.

An arc or polygon of at least 32 vertices gets the bounding boxes of runs of consecutive segments, with about the square root of its number of segments per run, and the search passes over the runs that lie too far away to hold the nearest segment, so that c does not grow in proportion to the number of vertices. On one machine, connecting 1 million points to 400 square rings takes 1 s when each ring has 10 001 vertices, and 0.3 s when it has 5. The boxes only skip work: the result, including which of equally near segments is taken, is the same as that of a search through every segment. They are built once per call, at one box per run, when there are at least as many points as such arcs. [[connect_info]], [[dist_info]], [[connect_eq]] and [[connect_ne]] use them too; the reversed argument order (variant 3) and [[connect_matrix]] do not.

**Since GeoDMS 20.29.0** the search also takes the arcs and polygons nearest first (#1334). It went through those whose bounding box lay in a box around the point, in the order of the spatial index, and shrank that box as it found nearer ones. Among many short arcs, such as roads cut into segments with [[arc2segm]], a point then measured most of the arcs in that box before it had shrunk. Now the search takes them in the order of the distance to their bounding box, and stops at the first that lies farther than the nearest one found so far. On another machine, a laptop with 8 threads, [[connect_info]] of 1 million points to the 400 rings above, cut into 4 million arcs of two points, took 141 to 222 s and now takes 8 s; to the rings of 10 001 vertices it went from 7.7 to 16 s to 2.1 s, and to the rings of 5 vertices from 0.7 to 1.1 s to 0.6 s. A filter of [[connect_eq]] or [[connect_ne]] that refuses the nearest candidates, or a maximum distance, no longer costs repeated searches over growing boxes. The distance is the same as before, and so is which of equally near arcs is taken. What can differ from 20.28.0 is which of equally near segments of one polygon with several rings, or of one arc with several linestrings, is taken: that depended on which arcs the search had measured before it, and now it depends on that polygon or arc alone. It is still [[not specified|Deterministic-and-unspecified-results]], as above.

## since version

The reversed argument order, syntax 3, since 20.19.2.

## example

variant 1:

```
attribute<destination> destination_rel  (origin) := connect(destination/geometry, origin/geometry);
```

| origin/geometry  |**destination_rel** |
|------------------|-------------------:|
| xy(115135; 401331) |              **0** |            
| xy(111803; 399476) |              **1** |            
| xy(114903; 399289) |              **2** |            
| xy(111353; 401729) |              **3** |            
| xy(111741; 398696) |              **1** |            

*domain origin, nr of rows = 5*

| destination/geometry |
|----------------------|
| xy(115131; 401331)     |
| xy(112601; 399138)     |
| xy(114903; 398600)     |
| xy(112156; 401729)     |

*domain destination, nr of rows = 4*

variant 2:

```
unit<uint32> location2road := connect(road/geometry, location/geometry);
```

| road/geometry                                         |
|-------------------------------------------------------|
| {2: xy(112631; 399246) xy(111866; 398599)}                  |
| {3: xy(111866; 398599) xy(111924; 399495) xy(111524; 401801)} |
| {2: xy(114921; 401529) xy(114823; 398584)}                  |

*domain road, nr of rows = 3*

| location/geometry |
|-------------------|
| xy(114903; 398600)  |
| xy(111741; 398696)  |
| xy(112601; 399138)  |
| xy(114903; 399289)  |
| xy(111803; 399476)  |
| xy(115135; 401331)  |
| xy(111353; 401729)  |
| xy(112156; 401729)  |

*domain location, nr of rows = 8*

| **location2road/geometry**                                  |
|-------------------------------------------------------------|
| **{2: xy(112631; 399246) xy(112560; 399186)}**                  |
| **{2: xy(111866; 398599) xy(111872; 398688)}**                  |
| **{2: xy(114921; 401529) xy(114915; 401338)}**                  |
| **{2: xy(114903; 398600) xy(114824; 398603)}**                  |
| **{2: xy(111741; 398696) xy(111872; 398688)}**                  |
| **{2: xy(112601; 399138) xy(112560; 399186)}**                  |
| **{2: xy(114903; 399289) xy(114847; 399291)}**                  |
| **{2: xy(111803; 399476) xy(111922; 399468)}**                  |
| **{2: xy(115135; 401331) xy(114915; 401338)}**                  |
| **{2: xy(111353; 401729) xy(111531; 401760)}**                  |
| **{2: xy(112156; 401729) xy(111555; 401625)}**                  |
| **{2: xy(114824; 398603) xy(114823; 398584)}**                  |
| **{2: xy(111872; 398688) xy(111922; 399468)}**                  |
| **{2: xy(112560; 399186) xy(111866; 398599)}**                  |
| **{2: xy(114847; 399291) xy(114824; 398603)}**                  |
| **{3: xy(111922; 399468) xy(111924; 399495) xy(111555; 401625)}** |
| **{2: xy(114915; 401338) xy(114847; 399291)}**                  |
| **{2: xy(111531; 401760) xy(111524; 401801)}**                  |
| **{2: xy(111555; 401625) xy(111531; 401760)}**                  |

*domain location2road, nr of rows = 19*

## see also

- [[connect_eq]]
- [[connect_ne]]
- [[connect_neighbour]]
- [[connect_info]]
- [[capacitated_connect]]