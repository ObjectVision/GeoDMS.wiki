*[[Geometric functions]] centroid*

![](images/centroid_function.png)

## syntax

- centroid(*polygon_data_item*)

## definition

centroid(*polygon_data_item*) results in a [[point]] [[data item]] with the **centroid** of the *polygon_data_item* [[argument]].

## description

The [centroid](https://en.wikipedia.org/wiki/Centroid) of a [[polygon]] does not have to be located within the polygon. Use the [[centroid_or_mid]] function to find a point always located within or at the border of that polygon such that [[point_in_polygon]] would return true.

A polygon with a null vertex results in a null point, as it does for [[area]]; since GeoDMS 20.25.0 [[centroid_or_mid]] and [[mid]] do the same.

## applies to

- [[data item]] *polygon_data_item* with fpoint or dpoint [[value type]] and [[composition|Composition]] polygon

## example

```
attribute<point_rd> centroid (district) := centroid(district/geometry);
```

| district/geometry      | **centroid**         |
|------------------------|----------------------|
| {21: xy(113810; 403025) ... | **xy(113049; 402955)** |
| {17: xy(113269; 400990) ... | **xy(112704; 401159)** |
| {19: xy(115099; 401238) ... | **xy(114017; 401268)** |

*domain district, nr of rows = 3*

## implementation details

see code from: https://github.com/ObjectVision/GeoDMS/blob/v13/rtc/dll/src/geo/Centroid.h
![image](https://github.com/ObjectVision/GeoDMS/assets/2284361/1a45e0c4-8ab6-4eae-9b5b-92d2f9cd5c2e)

## see also

- [[centroid_or_mid]]