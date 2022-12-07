---
title: IsDefined
permalink: /IsDefined/
---

*[Predicates functions](/Predicates_functions "wikilink") IsDefined*

## syntax

-   IsDefined(*a*)

## definition

IsDefined(*a*) results in a boolean [data item](/data_item "wikilink")
with values **True for non [null](/null "wikilink") and False for
[null](/null "wikilink") values** of [data item](/data_item "wikilink")
*a*.

## applies to

-   [data item](/data_item "wikilink") with Numeric, Point or string
    [value type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<bool>` IsDefined (ADomain) := `**`IsDefined`**`(A);`

|            |           |                |
|------------|-----------|----------------|
| A(float32) |           | **IsDefinedA** |
| 0          | **True**  |                |
| null       | **False** |                |
| 1000000    | **True**  |                |
| -2.5       | **True**  |                |
| 99.9       | **True**  |                |

*ADomain, nr of rows = 5*

## see also

-   [MakeDefined](/MakeDefined "wikilink")
-   [isNull](/isNull "wikilink")