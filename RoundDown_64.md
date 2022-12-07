---
title: RoundDown 64
permalink: /RoundDown_64/
---

*[Conversion functions](/Conversion_functions "wikilink") roundDown_64*

## syntax

roundDown_64(*a*)

## definition

roundDown_64(*a*) results in a **integer data item rounded off
downwards** from [data item](/data_item "wikilink") *a*. Float32/64
[data items](/data_item "wikilink") are rounded off to the int64 [value
type](/value_type "wikilink").

## applies to

-   [data item](/data_item "wikilink") with float32 or float64 [value
    type](/value_type "wikilink")

## since version

5.45

## example

[`attribute`](/attribute "wikilink")<int32>` roundDown_64A (ADomain) := `**`roundDown_64`**`(A);`

|       |        |                   |
|-------|--------|-------------------|
| A     |        | **roundDown_64A** |
| 1.49  | **1**  |                   |
| 1.5   | **1**  |                   |
| -1.49 | **-2** |                   |
| -1.5  | **-2** |                   |
| -1.51 | **-2** |                   |

*ADomain, nr of rows = 5*

## see also

-   [roundDown](/roundDown "wikilink")