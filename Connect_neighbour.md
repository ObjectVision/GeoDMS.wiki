*[[Network functions]] connect_neighbour*

## syntax

- connect_neighbour(*point_dataitem*)
- connect_neighbour(*point_dataitem*, *relation*)

## definition

The connect_neighbour(*point_dataitem*) results in a [[relation]] for and towards the [[domain unit]] of the *point_dataitem*, referring to the **nearest point** in the *point_dataitem* **not being the point itself.**

The connect_neighbour(*point_dataitem*, *relation*) function results in a relation for and towards the domain unit of the *point_dataitem*, referring to the
nearest point in the *point_dataitem* not being the point itself and being a point within the *relation*.

## description

The connect_neighbour is a special variant of the first variant of the [[connect]] function.

The connect(*point_dataitem*, *point_dataitem*) function results in a relation to the nearest point, usually the same point. The connect_neighbour function results in the relation to the nearest point, not being the same point.

Of several equally near points, which one is taken is [[not specified|Deterministic-and-unspecified-results]], as for [[connect]]: a configuration or a test must not depend on it. A point with several neighbours at the same distance, as on a regular grid, got another one of them in GeoDMS 20.23.1 than before (#1289).

## applies to

- [[data item]] *point_dataitem* with Point [[value type]].

## conditions

The [[domain unit]] of [[arguments|argument]] *point_dataitem* and *relation* must match.

## since version

7.047

## example
```
attribute<origin> origin_rel (origin) := connect_neighbour(origin/geometry);
```

| origin/geometry  |**origin_rel** |
|------------------|---------------|
| xy(115135; 401331) | **2**         |
| xy(111803; 399476) | **4**         |
| xy(114903; 399289) | **0**         |
| xy(111353; 401729) | **1**         |
| xy(111741; 398696) | **1**         |

*domain origin, nr of rows = 5*

## see also

- [[connect]]