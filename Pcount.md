*[[Aggregation functions]] pcount*

## syntax

- pcount(*a*)
- pcount_uint8(*a*), pcount_uint16(*a*), pcount_uint32(*a*), pcount_uint64(*a*)

## description

- pcount(a) is defined as the count of the **number of entries** of a [[relation]] in the related [[domain unit]], so pcount(a) is a synonym for [[count]](a, a). The values type is the cardinality type of the values of the domain of *a*, i.e Int8, UInt8 -> UInt8; Int16, UInt16 -> UInt16, Int32, UInt32, SPoint, WPoint -> UInt32, Int64, UInt64, IPoint, UPoint -> UInt64.
- pcount_uint(8|16|32|64)(a) are pcount variants resulting in uint8, uint16, uint32, or uint64 [[data items|data item]] respectively, which can be useful when one knowns that the number of occurences of each value of *a* does not exceed the maximum number of the specified values type.

The domain of these functions is set to the values unit of the argument *a*.

Use the [[has_any]](a) function if only the occurence of values is required.

## applies to

- [[attribute]] *a* with uint2, uint4, uint8, uint16, uint32, uint64, spoint, wpoint, ipoint, upoint or bool [[value type]]

## example

```
attribute<uint32> pcountReg (Region) := pcount(City/Region_rel);
```

| City/Region_rel |
|----------------:|
| 0               |
| 1               |
| 2               |
| 1               |
| 3               |
| null            |
| 3               |

*domain City, nr of rows = 7*


| **pcountReg** |
|--------------:|
| **1**         |
| **2**         |
| **1**         |
| **2**         |
| **0**         |

*domain Region, nr of rows = 5*

## see also

- [[count]]
- [[has_any]]
