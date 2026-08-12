*[[Geometric functions]] point_in_polygon*

![](images/point_in_polygon_function.png)

## syntax

- point_in_polygon(*point_data_item*, *polygon_data_item*)

## definition

point_in_polygon(*point_data_item*, *polygon_data_item*) results for each point of the *point_data_item* in a [[relation]] towards the [[domain unit]] of the *polygon_data_item* **in which the point is located**.

The resulting [[values unit]] is the domain unit of the *polygon_data_item*.

If a point is not located in any polygon, the function results in a [[null]] value (the yellow point in the image). If a point is located in multiple polygons, the function results in the 'first' relation found. As the function uses a tile specific spatial index, the concept of what is first is dependent on the tile division. With the same tile division, the function is deterministic, but if the tile division is changed this can influence the results of this point_in_polygon function. If you want to explicitly configure the ranking of the polygons in these cases, use the [[point_in_ranked_polygon]] function.

## description

The point_in_polygon function was used in earlier versions of the GeoDMS to rasterize polygon data. Since version 6.025, it is advised to use the 
 [[poly2grid]] function for this purpose.

## performance

O(n log p + n * k) where n = number of points, p = number of polygons, and k = average polygon complexity. Builds a spatial index on polygons for efficient lookup. For large-scale rasterization, prefer [[poly2grid]].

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