---
title: Complement
permalink: /Complement/
---

*[Logical functions](/Logical_functions "wikilink") complement*

## syntax

-   complement(*a*)

## definition

complement(*a*) results in the**logical negation** of the boolean or
integer [data item](/data_item "wikilink") *a*. In this bitwise
operation, a true or 1 value is returned if the original bit value was
false or 0 and vice versa.

The [values unit](/values_unit "wikilink") of the resulting [data
item](/data_item "wikilink") is the [values
unit](/values_unit "wikilink") of [data item](/data_item "wikilink")
*a*.

## description

complement is a bitwise operation.

## applies to

-   [data item](/data_item "wikilink") with bool, (u)int8, (u)int16,
    (u)int32 or (u)int64 [value type](/value_type "wikilink")

## since version

7.023

## example

[`attribute`](/attribute "wikilink")<uint8>` complementA (ADomain) := `**`complement`**`(A);`