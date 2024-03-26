*[[Geometric functions]] Get_Y*

**The Get_Y function is disabled since the 14.15.3 version, as it resulted in grid coordinates for the id of a grid cell, even if it had a relation to a geographic coordinate system. We are reimplementing this function so it would result in coordinates in the geographic coordinate system instead of grid coordinates in these cases.**

[[images/PointRow_function.png]]

## syntax

- Get_Y(*point data item*)

## definition

Get_Y(*point data item*) results in a [[data item]] with the **Y coordinates** of the [[argument]] *point data item*.

## applies to

data item *point data item* with a Point [[value type]]

## example

```
attribute<float32> Point_Y (ADomain) := Get_Y(pointXY);
```

| pointXY          | **Point_Y** |
|------------------|------------:|
| {401331, 115135} | **401331**  |
| {399476, 111803} | **399476**  |
| {399289, 114903} | **399289**  |
| {401729, 111353} | **401729**  |
| {398696, 111741} | **398696**  |

*ADomain, nr of rows = 5*

## see also

- [[Get_Y]]