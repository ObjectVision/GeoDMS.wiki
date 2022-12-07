---
title: RoundUp 64
permalink: /RoundUp_64/
---

*[Conversion functions](/Conversion_functions "wikilink") roundUp_64*

## syntax

roundUp_64(*a*)

## definition

roundUp_64(*a*) results in a **integer data item rounded off upwards**
from [data item](/data_item "wikilink") *a*. Float32/64 [data
items](/data_item "wikilink") are rounded off to the int64 [value
type](/value_type "wikilink").

## applies to

-   [data item](/data_item "wikilink") with float32 or float64 [value
    type](/value_type "wikilink")

## since version

5.45

## example

[`attribute`](/attribute "wikilink")<int32>` roundUp_64A (ADomain) := `**`roundUp_64`**`(A);`

|       |        |                 |
|-------|--------|-----------------|
| A     |        | **roundUp_64A** |
| 1.49  | **2**  |                 |
| 1.5   | **2**  |                 |
| -1.49 | **-1** |                 |
| -1.5  | **-1** |                 |
| -1.51 | **-1** |                 |

*ADomain, nr of rows = 5*

## see also

-   [roundUp](/roundUp "wikilink")