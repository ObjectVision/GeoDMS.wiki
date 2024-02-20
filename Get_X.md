*[[Geometric functions]] Get_X*

[[images/PointCol_function.png]]

## syntax

- Get_X(*point data item*)

## definition

Get_X(*point data item*) results in a [[data item]] with the **X coordinates** of the *point data item* [[point]] data item.

## applies to

data item *point data item* with a Point [[value type]]

## example

```
attribute<float32> Point_X (ADomain) := Get_X(pointXY);
```

| pointXY          | **Point_X ** |
|------------------|-------------:|
| {401331, 115135} | **115135**   |
| {399476, 111803} | **111803**   |
| {399289, 114903} | **114903**   |
| {401729, 111353} | **111353**   |
| {398696, 111741} | **111741**   |

*ADomain, nr of rows = 5*

## see also

- [[Get_X]]