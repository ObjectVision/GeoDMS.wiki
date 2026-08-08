*[[Aggregation functions]] minimum ifdefined*

> **Note:** this function will be available in GeoDMS 20.10.0 or later.

## syntax

- min_ifdefined(*a*)
- min_ifdefined(*a*, *relation*)

## definition

A variant of the [[minimum|min]] aggregation that results in [[null]] where [[min]] would report the maximum value of the [[value type]]:

- min_ifdefined(*a*) results in a [[parameter]] with the **minimum** of the defined values of [[attribute]] *a*, or null when *a* holds no defined value at all.
- min_ifdefined(*a*, *relation*) results in an attribute with, per group of *[[relation]]*, the **minimum** of the defined values, or null for groups in which no defined value occurs (including empty groups). The [[domain unit]] of the resulting attribute is the [[values unit]] of the relation.

It is the aggregation analogue of the elementwise [[min_elem_ifdefined]] function.

## applies to

- attribute *a* with Numeric or Point value type (unlike [[min]], not defined for string data)
- *relation* with value type of the group CanBeDomainUnit

## conditions

1. The values unit of the resulting data item should match with regard to value type and [[metric]] with the values unit of attribute *a*.
2. The domain of [[argument]] *a* and *relation* must match.

## example

```
attribute<uint32> minNrInhRegion (Region) := min_ifdefined(City/NrInhabitants, City/Region_rel);
```

| City/NrInhabitants | City/Region_rel |
|-------------------:|----------------:|
| 550                | 0               |
| 525                | 1               |
| 300                | 2               |
| 500                | 1               |
| 200                | 3               |
| 175                | null            |
| null               | 3               |

*domain City, nr of rows = 7*

| **minNrInhRegion** |
|-------------------:|
| **550**            |
| **500**            |
| **300**            |
| **200**            |
| **null**           |

*domain Region, nr of rows = 5*

Region 4 has no cities, so [[min]] would report 4294967294 (the maximum of uint32) there; min_ifdefined reports null.

## see also

- [[minimum|min]]
- [[min_alldefined]]
- [[min_elem_ifdefined]]
- [[max_ifdefined]]
