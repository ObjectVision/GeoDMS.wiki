*[[Geometric functions]] Get_Y*

![](images/PointRow_function.png)

## syntax

- get_y(*point data item*)

## definition

get_y(*point data item*) results in a [[data item]] with the **Y coordinates** of the [[argument]] *point data item*.

A [[null]] point results in a null y-coordinate, for the integer point types (ipoint, spoint, wpoint, upoint) as well as for the float point types.

## applies to

data item *point data item* with a Point [[value type]]

## example

```
attribute<float32> Point_Y (ADomain) := get_y(pointXY);
```

| pointXY          | **Point_Y** |
|------------------|------------:|
| xy(115135; 401331) | **401331**  |
| xy(111803; 399476) | **399476**  |
| xy(114903; 399289) | **399289**  |
| xy(111353; 401729) | **401729**  |
| xy(111741; 398696) | **398696**  |

*ADomain, nr of rows = 5*

## see also

- [[Get_X]]