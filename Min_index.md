*[[Aggregation functions]] min_index*

## syntax

- min_index(*a*)
- min_index(*a*, *relation*)

## definition

- min_index(*a*) results in a [[parameter|parameter]] with the [[index number|index numbers]] of the **minimum** value of the non [[null]] values of [[attribute]] *a*.
- min_index(*a*, *relation*) results in an [[attribute]] with the index numbers of the **minimum** values of the non null values of attribute *a*, grouped by *[[relation]]*. The [[domain unit]] of the resulting attribute is the [[values unit]] of the *relation* attribute.

## description

The min_index function is not defined for string [[data items|data item]].

## applies to
- attribute *a* with Numeric, Point or boolean [[value type]]
- *relation* with [[value type]] of the group CanBeDomainUnit

## conditions

The [[values unit]] of the resulting data item should be the domain unit of [[argument]] *a*.

**Since GeoDMS 20.22.0** min_index also finds a minimum that equals the largest value of the value type. Before, it took a value only when it was below that largest value, so for an attribute, or a group of the *relation*, whose values all equalled it, it resulted in [[null]] instead of the index of the first of them.

## since version

7.184

## performance

- **Without relation**: O(n) where n = number of elements in the domain of *a*. Single pass tracking minimum value and its index.
- **With relation**: O(n) where n = number of elements in the domain of *a*. Tracks minimum value and index per group during a single pass.

## example

```
parameter<City> min_index_NrInh                := min_index(City/NrInhabitants); result = 5
attribute<City> min_index_NrInhRegion (Region) := min_index(City/NrInhabitants, City/Region_rel);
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

| **min_index_NrInhRegion** |
|--------------------------:|
| **0**                     |
| **3**                     |
| **2**                     |
| **4**                     |
| **null**                  |

*domain Region, nr of rows = 5*

## see also

- [[max_index]]
- [[min]]