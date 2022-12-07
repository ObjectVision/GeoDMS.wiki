---
title: RoundToZero 64
permalink: /RoundToZero_64/
---

*[Conversion functions](/Conversion_functions "wikilink")
roundToZero_64*

## syntax

roundToZero_64(*a*)

## definition

roundToZero_64(*a*) results in a **integer data item rounded towards
zero** from [data item](/data_item "wikilink") *a*. Float32/64 [data
items](/data_item "wikilink") are rounded off to the int64 [value
type](/value_type "wikilink").

## applies to

-   [data item](/data_item "wikilink") with float32 or float64 [value
    type](/value_type "wikilink")

## since version

5.45

## example

[`attribute`](/attribute "wikilink")<int32>` roundToZero_64A (ADomain) := `**`roundToZero_64`**`(A);`

|       |        |                     |
|-------|--------|---------------------|
| A     |        | **roundToZero_64A** |
| 1.49  | **1**  |                     |
| 1.5   | **1**  |                     |
| -1.49 | **-1** |                     |
| -1.5  | **-1** |                     |
| -1.51 | **-1** |                     |

*ADomain, nr of rows = 5*

## see also

-   [roundToZero](/roundToZero "wikilink")