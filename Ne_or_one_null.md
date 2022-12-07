---
title: Ne or one null
permalink: /Ne_or_one_null/
---

*[Ordering functions](/Ordering_functions "wikilink") not equals or one
side has null values*

## syntax

-   ne_or_one_null(*a*, *b*)

## definition

ne_or_one_null(*a*, *b*) results in a boolean [data
item](/data_item "wikilink") indicating if the values of [data
item](/data_item "wikilink") *a* are **not equal to** the corresponding
values of [data item](/data_item "wikilink") *b* or if the corresponding
**values of [data items](/data_item "wikilink") *a* or *b* are null**.

## description

The comparison between two missing values (null = null) results in the
value False.

## applies to

Data items with Numeric, Point, or string [value
type](/value_type "wikilink")

## conditions

1.  [Domain](/domain_unit "wikilink") of the
    [arguments](/argument "wikilink") must match or be
    [void](/void "wikilink")
    ([literals](https://en.wikipedia.org/wiki/Literal_(computer_programming))\]
    or [parameters](/parameter "wikilink") can be compared to [data
    items](/data_item "wikilink") of any
    [domain](/domain_unit "wikilink")).
2.  [Arguments](/argument "wikilink") must have matching:
    -   [value type](/value_type "wikilink")
    -   [metric](/metric "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<bool>` neAB (CDomain) := `**`ne_or_one_null`**`(A, B);`

## see also

-   [not equals](/Ne "wikilink")