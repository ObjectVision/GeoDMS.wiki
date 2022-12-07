---
title: Float isNearby
permalink: /Float_isNearby/
---

[Ordering functions](/Ordering_functions "wikilink") float_isNearby

## syntax

-   float_isNearby(*a*, *b*, *margin*)

## definition

float_isNearby(*a*, *b*, *margin*) results in a boolean [data
item](/data_item "wikilink") indicating if the values of [data
item](/data_item "wikilink") *a* are **within the margin** *margin* of
the corresponding values of [data item](/data_item "wikilink") *b*.

## description

With floating point data values, due to round offs, it can be useful to
compare results and accept a margin in which the comparison still
results in a True value. Use the float_isNearby function in stead of the
[==](/eq "wikilink") function in these cases.

The comparison between two missing values results in the value True.

The point_isNearBy function can be used in the similar manner as the
float_isNearby function if the [data items](/data_item "wikilink") *a*
and *b* are of a point [value type](/value_type "wikilink").

## applies to

[Data items](/data_item "wikilink") *a*, *b*, *margin* with float32/64
[value type](/value_type "wikilink")

## conditions

1.  [Domain](/domain_unit "wikilink") of the
    [arguments](/argument "wikilink") must match or be
    [void](/void "wikilink")
    ([1](https://en.wikipedia.org/wiki/Literal_(computer_programming)%7Cliterals)
    or [parameters](/parameter "wikilink") can be compared to [data
    items](/data_item "wikilink") of any
    [domain](/domain_unit "wikilink")).
2.  [Arguments](/argument "wikilink") must have matching:
    -   [value type](/value_type "wikilink")
    -   [metric](/metric "wikilink") (only A and B)

## example

[attribute](/attribute "wikilink")<bool> ANearByB (CDomain) :=
**float_isNearby(**A, B, 0.99f**)**

|      |       |           |          |
|------|-------|-----------|----------|
| A    | B     |           | **AisB** |
| 0    | 0     | **True**  |          |
| 1    | 2     | **False** |          |
| 2.5  | 2.49  | **True**  |          |
| -100 | -98   | **False** |          |
| 999  | 998.5 | **True**  |          |
| null | 0.1   | **False** |          |
| null | null  | **True**  |          |
| 0    | null  | **False** |          |
| null | 100   | **False** |          |
| 100  | null  | **False** |          |

*CDomain, nr of rows = 10*

## see also

-   [equals](/eq "wikilink")