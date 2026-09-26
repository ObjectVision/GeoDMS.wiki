*[[Aggregation functions]] as_unique_list_with_null*

## syntax

- as_unique_list_with_null(*a*)
- as_unique_list_with_null(*a*, *relation*)

## definition

- as_unique_list_with_null(*a*) results in a [[parameter]] with a string listing **all** distinct values of [[attribute]] *a* — including [[null]] — separated by "; ".
- as_unique_list_with_null(*a*, *relation*) results in an attribute with such strings, one per partition defined by *[[relation]]*. The [[domain unit]] of the resulting attribute is the [[values unit]] of the *relation*. Each partition string contains the distinct values of *a* (including null) belonging to that partition.

## description

The result per partition is a string of the form `value1; value2; ...`, where:

- each distinct value occurs once, however often it occurs in *a*,
- values are listed in ascending order, with null **first**,
- null values in *a* are **included** and are shown as `<null>`.

This function is identical to [[as_unique_list|asUniqueList]] except that null values in *a* are listed as well. Elements mapped to a null partition (null *relation* value) are still excluded from all groups.

It relates to [[frequency_table_with_null]] as [[as_unique_list|asUniqueList]] relates to [[frequency_table]]: the same set of values, without the counts.

## applies to

- attribute *a* with any scalar [[value type]]
- *relation* with value type of the group CanBeDomainUnit

## conditions

1. The domain of [[argument]] *a* and *relation* must match.
2. Values of an integer [[value type]] must lie within the range of the values unit of *a*: a value outside it is an error, as for [[modus]] *(since 20.21.0)*.

## since version

20.12.0

## example

```
parameter<string> lifeStyleCodesWithNull := as_unique_list_with_null(City/LifeStyleCode);
// result = "<null>; 0; 1; 2"

attribute<string> lifeStyleCodesWithNullPerRegion (Region) := as_unique_list_with_null(City/LifeStyleCode, City/Region_rel);
```

| City/LifeStyleCode | City/Region_rel |
|-------------------:|----------------:|
| 2                  | 0               |
| 0                  | 1               |
| 1                  | 2               |
| 0                  | 1               |
| 1                  | 3               |
| 1                  | null            |
| null               | 3               |

*domain City, nr of rows = 7*

| **lifeStyleCodesWithNullPerRegion** |
|-------------------------------------|
| **"2"**                             |
| **"0"**                             |
| **"1"**                             |
| **"&lt;null&gt;; 1"**               |
| **""**                              |

*domain Region, nr of rows = 5*

City 6 (LifeStyleCode = null, Region_rel = 3) contributes `<null>` to Region 3. City 5 (Region_rel = null) is excluded from all groups. Region 1 lists `0` once, although two of its cities have that value.

## see also

- [[as_unique_list|asUniqueList]] - variant that leaves null values of *a* out of the list
- [[frequency_table_with_null]] - the same values, each with the number of times it occurs
- [[unique_count]] - returns the number of distinct non-null values
- [[modus]] - returns only the most frequently occurring value
