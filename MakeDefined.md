---
title: MakeDefined
permalink: /MakeDefined/
---

*[Predicates functions](/Predicates_functions "wikilink") MakeDefined*

## syntax

-   MakeDefined(*a*, *value*)

## definition

MakeDefined(*a*, *value*) defines the [argument](/argument "wikilink")
***value* (often zero) for the [null](/null "wikilink")** values in
[data item](/data_item "wikilink") *a*.

## applies to

-   [data items](/data_item "wikilink") with Numeric, Point or string
    [value type](/value_type "wikilink")

## conditions

1.  The [values unit](/values_unit "wikilink") of the
    [arguments](/argument "wikilink") *a* and *value* must match.
2.  The [domain unit](/domain_unit "wikilink") of the
    [arguments](/argument "wikilink") must match or be
    [void](/void "wikilink")
    ([literals](https://en.wikipedia.org/wiki/Literal_(computer_programming))
    or [parameters](/parameter "wikilink") can be calculated with [data
    items](/data_item "wikilink") of any
    [domain](/domain_unit "wikilink")).

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<float32>` MakeDefined (ADomain) := `**`MakeDefined`**`(A, 0f);`

|            |             |                  |
|------------|-------------|------------------|
| A(float32) |             | **MakeDefinedA** |
| 0          | **0**       |                  |
| null       | **0**       |                  |
| 1000000    | **1000000** |                  |
| -2.5       | **-2.5**    |                  |
| 99.9       | **99.9**    |                  |

## see also

-   [IsDefined](/IsDefined "wikilink")