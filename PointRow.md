*[[Geometric functions]] PointRow*

![](images/PointRow_function.png)

## syntax

- PointRow(*point data item*)

## definition

PointRow(*point data item*) results in a [[data item]] with the **row numbers** of the *point data item* [[point]] data item.

_Be aware, the result is depending on the [[XY order]]._

## applies to

data item *point data item* with a Point [[value type]]

## example

```
attribute<float32> PointRowXY (ADomain) := PointRow(pointXY);
```

| pointXY          | **PointRowXY** |
|------------------|---------------:|
| xy(115135; 401331) | **401331**     |
| xy(111803; 399476) | **399476**     |
| xy(114903; 399289) | **399289**     |
| xy(111353; 401729) | **401729**     |
| xy(111741; 398696) | **398696**     |

*ADomain, nr of rows = 5*

## see also

- [[PointCol]]