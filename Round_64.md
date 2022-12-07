---
title: Round 64
permalink: /Round_64/
---

*[Conversion functions](/Conversion_functions "wikilink") round_64*

## syntax

round_64(*a*)

## definition

round_64(*a*) results in a **integer data item rounded off** from [data
item](/data_item "wikilink") *a*. Float32/64 [data
items](/data_item "wikilink") are round_64ed off to the int64 [value
type](/value_type "wikilink").

## applies to

-   [data item](/data_item "wikilink") with float32 or float64 [value
    type](/value_type "wikilink")

## since version

5.45

## example

[`attribute`](/attribute "wikilink")<int32>` round_64A (ADomain) := `**`round_64`**`(A);`

|       |        |               |
|-------|--------|---------------|
| A     |        | **round_64A** |
| 1.49  | **1**  |               |
| 1.5   | **2**  |               |
| -1.49 | **-1** |               |
| -1.5  | **-1** |               |
| -1.51 | **-2** |               |

*ADomain, nr of rows = 5*

## see also

-   [round](/round "wikilink")