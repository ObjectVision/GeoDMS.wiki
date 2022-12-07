---
title: Bitand
permalink: /Bitand/
---

*[Logical functions](/Logical_functions "wikilink") bitand*

## syntax

-   bitand(*a*,*b*)

## definition

bitand(*a*,*b*) results in the **logical and** of two boolean or integer
[data items](/data_item "wikilink") *a* and *b*. In this bitwise
comparison, a true or 1 value is returned if both
[arguments](/argument "wikilink") have a true or 1 value at the bit
position compared and a false or 0 value if not.

The [values unit](/values_unit "wikilink") of the resulting [data
item](/data_item "wikilink") is the [values
unit](/values_unit "wikilink") of [data item](/data_item "wikilink")
*a*.

## description

bitand is a bitwise operation.

## applies to

-   [data items](/data_item "wikilink") with bool, (u)int8, (u)int16,
    (u)int32 or (u)int64 [value type](/value_type "wikilink")

## conditions

The [domain unit](/domain_unit "wikilink") and [values
unit](/values_unit "wikilink") of [arguments](/argument "wikilink") *a*
and *b* must match.

## since version

5.15

## example

`attribute`<uint8>` bitandAB (ADomain) := `**`bitand`**`(A, B);`

|      |     |          |              |
|------|-----|----------|--------------|
| A    | B   |          | **bitandAB** |
| 0    | 2   | **0**    |              |
| 1    | 2   | **0**    |              |
| 2    | 2   | **2**    |              |
| 3    | 2   | **2**    |              |
| null | 2   | **null** |              |

*ADomain, nr of rows = 5
*

## see also

-   [bitor](/bitor "wikilink")
-   [complement](/complement "wikilink")
-   [or](/or "wikilink") (\|\|)