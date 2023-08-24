*[[Aggregation functions]] nth_element*

## description

This operator finds the value of a *ranked* attribute, where the *target* is reached, which can be done in partition.

## syntax

- nth_element(*rank*, *target*)
- nth_element(*rank*, *target*, *relation*)

## definition

- nth_element(*rank*, *target*) results in a [[parameter|parameter]] with the **nth element of the ascending sorted attribute** *rank*.
- nth_element(*rank*, *target*, *relation*) results in an [[attribute]] with the **nth elements of the ascending sorted attribute** *rank*, grouped by *[[relation]]*. The [[domain unit]] of the resulting attribute is the [[values unit]] of the relation.

## applies to

- attribute *rank* with numeric (uint2, uint4, uint8, uint32 or bool [[value type]])
- attribute *target* with uint32 value type
- *relation* with [[value type]] of the group CanBeDomainUnit

## conditions

1.  The values unit of the resulting [[data item]] should match with regard to value type and [[metric]] with  the values unit of attribute *rank*
2.  The domain of [[argument]] *rank* and *relation* must match,
3.  # The domain of argument *target* must be the same as the resulting domain or *target* must be a parameter.

## since version

5.61

## example

```
1. parameter<uint32>  nth_elementNrInh                := nth_element(City/NrInhabitants, 2); result = 300
2. attribute<float32> nth_elementNrInhRegion (Region) := 
     nth_element(
          City/NrInhabitants
        , 0
        , City/Region_rel
     );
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


| **nth_elementNrInhRegion** |
|---------------------------:|
| **550**                    |
| **500**                    |
| **300**                    |
| **200**                    |
| **null**                   |

*domain Region, nr of rows = 5*

```
attribute<uint32>  Afkapgrens (AllocRegion) :=  nth_element(
						     Suitablity/result                // rank
						   , Claims/claim_nieuw_bos[uint32]   // target
						   , AllocRegion/per_rdc_25m          // relation
						);
```


## see also

- [[nth_element_weighted]]
- [[rth_element]]