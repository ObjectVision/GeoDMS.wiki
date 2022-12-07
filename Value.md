---
title: Value
permalink: /Value/
---

*[Conversion functions](/Conversion_functions "wikilink") value*

## syntax

-   value(*a*, *values unit*)
-   *a*\[*values unit*\]

## definition

The value(*a*, *values unit*) function configures or converts **the
values unit of data item or literal *a***.

## description

The value function is a synonym for the [convert](/convert "wikilink")
function.

The value function is usually used to define [values
units](/values_unit "wikilink") for new [data
items](/data_item "wikilink"), the [convert](/convert "wikilink")
function to convert [data items](/data_item "wikilink") to other [values
units](/values_unit "wikilink").

Since GeoDMS version 7.015 the value function can be used for
[coordinate conversions](/coordinate_conversions "wikilink") to convert
the values of related [geographic](/Geography "wikilink") domains, for
example to make a [relational attribute](/relation "wikilink") from a
[vector](/Vector_data "wikilink") to a [grid](/Grid "wikilink") domain.

## applies to

-   [data item](/data_item "wikilink") with Numeric, Point, uint2, uint4
    or bool [value type](/value_type "wikilink")

## conditions

1.  The value function is not (yet) implemented to cast integer [values
    units](/values_unit "wikilink") to strings (use the
    [string](/string "wikilink") function instead).
2.  The number of dimensions of the resulting [value
    type](/value_type "wikilink") should match with the source [value
    type](/value_type "wikilink") (e.g. a one-dimensional [data
    item](/data_item "wikilink") can not be converted to a
    two-dimensional data type).

## since version

-   5.15
-   syntax: *a*\[*values unit*\]: since 5.97

## example

`1. `[`parameter`](/parameter "wikilink")<euro>` amount := `**`value`**`(7, euro); `
`2. `[`parameter`](/parameter "wikilink")<euro>` amount := 7`**`[`**`euro`**`]`**`;`

With these expressions, the GeoDMS becomes aware that the values of
these [data items](/data_item "wikilink") are expressed in euros (with
the [value type](/value_type "wikilink") and
[metric](/metric "wikilink") as configured for the euro [values
unit](/values_unit "wikilink")).

The [data item](/data_item "wikilink") can now be e.g. be summed with
other [data items](/data_item "wikilink") expressed in euros, but not
with other [data items](/data_item "wikilink") expressed e.g. in dollars
or kg.

## see also

-   [convert](/convert "wikilink")