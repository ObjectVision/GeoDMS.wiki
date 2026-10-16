*[[Geometric functions]] centroid_or_mid*

![](images/centroid_or_mid_function.png)

## syntax

- centroid_or_mid(*polygon_data_item*)

## definition

centroid_or_mid(*polygon_data_item*) results in a [[point]] [[data item]] with

1.  the **[[centroid]]** if it is located in the [[polygon]]
2.  or else the [[mid]] of the polygon_dataitem [[argument]]. The [[mid]] of a polygon is calculated as the middle point of the coordinates of the polygon in such a way that it is always located within the polygon. See [here](https://github.com/ObjectVision/GeoDMS/blob/05c226bb521e51d16299bb532087098e30304618/rtc/dll/src/geo/SelectPoint.h#L190) for a description.

## description

The centroid_or_mid function results in the centroid if it is located within the polygon or else in the [[mid]] of the polygon.
This means the result of the centroid_or_mid is always located within the polygon, or at its border such that [[point_in_polygon]] would return true.

In the image above the centroid is not located within the polygon. The centroid_or_mid function will still result in a point within the polygon.

**Since GeoDMS 20.25.0** a polygon with a null vertex results in a null point, as it does for [[area]], [[centroid]] and [[mid]]. Such vertices arise, for instance, when a dpoint polygon with a coordinate outside the int32 range is converted to an ipoint unit in millimetres. Before, centroid_or_mid ended the process with an access violation (0xC0000005) when every vertex of a polygon was null, and resulted in the first vertex of the polygon when only some were.

## applies to

data item *polygon_dataitem* with fpoint or dpoint [[value type]] and [[composition type|composition]] polygon.

## example

```
attribute<point_rd> centroid_or_mid (district) := centroid_or_mid(district/geometry);
```

| district/geometry      |**centroid_or_mid**   |
|------------------------|----------------------|
| {21: xy(113810; 403025) ... | **xy(113049; 402955)** |
| {17: xy(113269; 400990) ... | **xy(112704; 401159)** |
| {19: xy(115099; 401238) ... | **xy(114017; 401268)** |

*domain district, nr of rows = 3*

## see also

- [[centroid]]
- [[mid]]