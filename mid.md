*[[Geometric functions]] mid*

[[images/centroid_function.png]]

## syntax

- mid(*polygon_data_item*)

## definition

mid(*polygon_data_item*) results in a [[point]] [[data item]] with the **middle** of the *polygon_data_item* [[argument]].

## description

The middle of a [[polygon]] is determined by taking the 50% percentile of a set of evenly distributed horizontal scan lines that cross with the bounding box of that polygon, and on that scan-line, the 50% percentile of a set of evenly distributed points on that scan-line that are within that polygon.

The middle of a polygon is unspecified when the polygon has multiple disconnected parts, especially when the scan line doesn't intersect with any part.

## applies to

- [[data item]] *polygon_data_item* with fpoint or dpoint [[value type]] and [[composition|composition type]] polygon




![image](https://github.com/ObjectVision/GeoDMS/assets/2284361/5a7d3698-72e9-46ec-a152-dd8a0c50b192)
