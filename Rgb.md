---
title: Rgb
permalink: /Rgb/
---

*[Conversion functions](/Conversion_functions "wikilink") rgb*

## syntax

-   rgb(*red*, *green*, *blue*)

## definition

rgb(*red*, *green*, *blue*) function results in a **uint32 rgb color
value** with the [data items](/data_item "wikilink"): *red*, *green* and
*blue* representing the red, green and blue aspects of the rgb value.

## applies to

-   [data items](/data_item "wikilink") with (u)int8, (u)int16 or
    (u)int32 [value type](/value_type "wikilink")

## conditions

1\. [data items](/data_item "wikilink") *red*, *green* and *blue* need
to match with regard to their [domain unit](/domain_unit "wikilink")
([literals](https://en.wikipedia.org/wiki/Literal_(computer_programming))
or [parameters](/parameter "wikilink") can be used with [data
items](/data_item "wikilink") of any [domain
unit](/domain_unit "wikilink")).

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<uint8>`  red   := uint8(254); `
[`parameter`](/parameter "wikilink")<uint8>`  green := uint8(128); `
[`parameter`](/parameter "wikilink")<uint8>`  blue  := uint8(  0);`
[`parameter`](/parameter "wikilink")<uint32>` rgb   := `**`rgb`**`(red, green, blue);`

*result = parameter rgb with rgb value: 254,128,0 (orange)*