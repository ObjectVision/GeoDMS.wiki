*[[Relational functions]] unique*

## syntax

- unique(*a*)

## definition

unique(*a*) results in a new [[domain unit]] with the **unique occurrences** of [[attribute]] *a*.

## description

This function generates a [[subitem]], named *Values*. This [[data item]] contains the values in attribute *a*, ordered according to the value type specific ordering, which is 
- ascending for numeric values
- lexicographical for point values, first ordered on row number, a.k.a. the y-coordinate, and values in the same row are ordered according to column number, aka the x-coordinate.
- lexicographical for string, and numeric sequence values; i.e. only ordered with respect to later elements when earlier elements are equal; for strings, elementes, a.k.a. characters are ordered according to their utf8 representation.

Values are not repeated and null values are skipped.

The *Values* data item can be used in a [[lookup]] (in case attribute a is a relation) or an [[rjoin]] function, to relate attributes to the new domain
unit, see the example.

## applies to

- attribute *a* with Numeric, Point, UInt2, UInt4, Bool or String value type

## example

```
unit<UInt32> Region := unique(City/RegionCode)
{
   attribute<string> name := rjoin(Values, City/RegionCode, City/RegionName);
}
```

| City/RegionCode | City/RegionName |
|----------------:|-----------------|
| 100             | Noord Holland   |
| 200             | Zuid Holland    |
| 300             | Utrecht         |
| 200             | Zuid Holland    |
| 400             | Noord Brabant   |
| null            | null            |
| 400             | null            |

*domain City, nr of rows = 7*

| **Region/Values** | Region/name   |
|------------------:|---------------|
| **100**           | Noord Holland |
| **200**           | Zuid Holland  |
| **300**           | Utrecht       |
| **400**           | Noord Brabant |

*domain Region, nr of rows = 5*

## see also

* [[unique_uint8_16_32_64]]