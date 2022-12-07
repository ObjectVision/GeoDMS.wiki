---
title: RoundDown
permalink: /RoundDown/
---

*[Conversion functions](/Conversion_functions "wikilink") roundDown*

## syntax

roundDown(*a*)

## definition

roundDown(*a*) results in a **integer data item rounded off downwards**
from [data item](/data_item "wikilink") *a*. Float32/64 [data
items](/data_item "wikilink") are rouded off to the int32 [value
type](/value_type "wikilink"), f/dpoint [data
items](/data_item "wikilink") to the ipoint [value
type](/value_type "wikilink").

## applies to

-   [data item](/data_item "wikilink") with float32, float64, fpoint or
    dpoint [value type](/value_type "wikilink")

## since version

5.45

## example

[`attribute`](/attribute "wikilink")<int32>` roundDownA (ADomain) := `**`roundDown`**`(A);`

|       |        |                |
|-------|--------|----------------|
| A     |        | **roundDownA** |
| 1.49  | **1**  |                |
| 1.5   | **1**  |                |
| -1.49 | **-2** |                |
| -1.5  | **-2** |                |
| -1.51 | **-2** |                |

*ADomain, nr of rows = 5*

## see also

-   [roundDown_64](/roundDown_64 "wikilink")
-   [round](/round "wikilink")
-   [roundUp](/roundUp "wikilink")
-   [roundToZero](/roundToZero "wikilink")