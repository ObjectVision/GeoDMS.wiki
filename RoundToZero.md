---
title: RoundToZero
permalink: /RoundToZero/
---

*[Conversion functions](/Conversion_functions "wikilink") roundToZero*

## syntax

roundToZero(*a*)

## definition

roundToZero(*a*) results in a **integer data item rounded off towards
zero** from [data item](/data_item "wikilink") *a*. Float32/64 [data
items](/data_item "wikilink") are rounded off to the int32 [value
type](/value_type "wikilink"), f/dpoint [data
items](/data_item "wikilink") to the ipoint [value
type](/value_type "wikilink").

## applies to

-   [data item](/data_item "wikilink") with float32, float64, fpoint or
    dpoint [value type](/value_type "wikilink")

## since version

5.45

## example

[`attribute`](/attribute "wikilink")<int32>` roundToZeroA (ADomain) := `**`roundToZero`**`(A);`

|       |        |                  |
|-------|--------|------------------|
| A     |        | **roundToZeroA** |
| 1.49  | **1**  |                  |
| 1.5   | **1**  |                  |
| -1.49 | **-1** |                  |
| -1.5  | **-1** |                  |
| -1.51 | **-1** |                  |

*ADomain, nr of rows = 5*

## see also

-   [roundToZero_64](/roundToZero_64 "wikilink")
-   [round](/round "wikilink")
-   [roundUp](/roundUp "wikilink")
-   [roundDown](/roundDown "wikilink")