*[[Geometric functions]] point_in_polygon*

![](images/point_in_polygon_function.png)

## syntax

- point_in_polygon(*point_data_item*, *polygon_data_item*)

## definition

point_in_polygon(*point_data_item*, *polygon_data_item*) results for each point of the *point_data_item* in a [[relation]] towards the [[domain unit]] of the *polygon_data_item* **in which the point is located**.

The resulting [[values unit]] is the domain unit of the *polygon_data_item*.

If a point is not located in any polygon, the function results in a [[null]] value (the yellow point in the image). If a point is located in multiple polygons, the function results in one of them, and which one is [[not specified|Deterministic-and-unspecified-results]]: it is the first one that the function's spatial index finds, which follows from how that index is built and can differ between versions of GeoDMS. A configuration, and a test, must not depend on which one it is. If you want to choose among overlapping polygons, use the [[point_in_ranked_polygon]] function; with a constant rank, that takes the polygon with the lowest index.

The first one found is kept because it is fast: a search that stops at the first polygon containing the point does not have to look at the rest. Choosing the lowest index instead made this function about 7 times slower on polygons that do not overlap; since GeoDMS 20.25.0, with the spatial index described below, the search to the end costs much less, but which polygon is found first remains unspecified.

**Since GeoDMS 20.23.1** the spatial index splits its nodes at another size (#1289), and that changed which of several overlapping polygons is found first: a point in 14 identical polygons (numbered 1 to 14) got polygon 14 where it got polygon 3. A configuration with overlapping polygons can therefore get other results for the points in the overlap after upgrading; a point in one polygon only gets the same result as before.

**Since GeoDMS 20.25.0** the spatial index keeps each polygon at a depth that follows from its size (a loose quadtree, #1292). Before, a polygon that crossed or touched one of the lines along which the index divides its area stayed at the top of the index, and every point whose search passed there was tested against it: in a dense set of small polygons, such as parcels or grid cells, thousands of them. A point in one polygon only gets the same result as before. For a point in several overlapping polygons, which one is found first changes again, so such a configuration can get other results for the points in the overlap after upgrading, as in 20.23.1.

## description

The point_in_polygon function was used in earlier versions of the GeoDMS to rasterize polygon data. Since version 6.025, it is advised to use the 
 [[poly2grid]] function for this purpose.

## performance

The function builds a spatial index over the polygons and tests each point against the polygons whose bounding box holds it: O(n log p + n * c), where n = number of points, p = number of polygons, and c = the cost of testing a point against such a polygon. For large-scale rasterization, prefer [[poly2grid]].

**Since GeoDMS 20.29.0** a point that is tested against a polygon of many vertices reads a small part of them (#1320). Before, the test walked all vertices of the polygon, so c grew with the number of vertices: on one machine, 10 million points over 400 squares took 11.3 s when each square had 10 001 vertices on its boundary and 0.2 s when it had 5. Now a polygon of at least 32 vertices gets an edge index: its height is cut into horizontal slabs, about one per 8 vertices, each with the edges that reach into it, and a point tests only the edges of its own slab. The same 10 million points take 0.36 s. The results are exactly the same as before.

The edge index is built only where it pays off: for the polygons whose bounding box touches the bounding box of all the points, and only when there are at least 4 points per such polygon. So the addresses of one village tested against all neighbourhoods of a country index only the neighbourhoods around the village, and a few points tested against many detailed polygons use no index. The index takes at most 4 edge numbers of 4 bytes per vertex of an indexed polygon, as much as the coordinates of a dpoint polygon, and is released when the function is done. [[point_in_ranked_polygon]] and [[point_in_all_polygons]] use the same index.

## applies to

- a [[data item]] *point_data_item* with Point [[value type]]
- a data item *polygon_data_item* with [[composition type|composition]] type polygon and Point value type

## example

```
attribute<district> district_rel (ADomain) := point_in_polygon(Adomain/point, district/geometry);
```

| point            |**district_rel** |
|------------------|----------------:|
| xy(115135; 401331) | **6**           |
| xy(111803; 399476) | **4**           |
| xy(114903; 399289) | **1**           |
| xy(111353; 401729) | **5**           |
| xy(111741; 398696) | **null**        |

*ADomain, nr of rows = 5*

| District/geometry|
|------------------------|
| {21:xy(113810; 403025),{4|
| {17:xy(113269; 400990),{4|
| {19:xy(115099; 403128),{4|
| {23:xy(113703; 402174),{4|
| {30:xy(114646; 401531),{4|
| {13:xy(114546; 402757),{4|
| {54:xy(113562; 405282),{4|

*domain District, nr of rows = 7*

## see also

- [[point_in_ranked_polygon]]
- [[point_in_all_polygons]]