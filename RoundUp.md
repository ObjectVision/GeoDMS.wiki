---
title: RoundUp
permalink: /RoundUp/
---

*[Conversion functions](/Conversion_functions "wikilink") roundUp*

## syntax

roundUp(*a*)

## definition

roundUp(*a*) results in a **integer data item rounded off upwards** from
[data item](/data_item "wikilink") *a*. Float32/64 [data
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

[`attribute`](/attribute "wikilink")<int32>` roundUpA (ADomain) := `**`roundUp`**`(A);`

|       |        |              |
|-------|--------|--------------|
| A     |        | **roundUpA** |
| 1.49  | **2**  |              |
| 1.5   | **2**  |              |
| -1.49 | **-1** |              |
| -1.5  | **-1** |              |
| -1.51 | **-1** |              |

*ADomain, nr of rows = 5*

## see also

-   [roundUp_64](/roundUp_64 "wikilink")
-   [round](/round "wikilink")
-   [roundDown](/roundDown "wikilink")
-   [roundToZero](/roundToZero "wikilink")