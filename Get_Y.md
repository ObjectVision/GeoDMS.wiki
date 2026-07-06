*[[Geometric functions]] Get_Y*

![](images/PointRow_function.png)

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

- [[Get_X]]