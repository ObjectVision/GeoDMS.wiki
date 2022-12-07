---
title: Bitor
permalink: /Bitor/
---

*[Logical functions](/Logical_functions "wikilink") bitor*

## syntax

-   bitor(*a*,*b*)

## definition

bitor(*a*,*b*) results in the **logical or** of two boolean or integer
[data items](/data_item "wikilink") *a* and *b*. In this bitwise
comparison, a true or 1 value is returned if any
[argument](/argument "wikilink") has a true or 1 value at the bit
position compared and a false or 0 value if not.

The [values unit](/values_unit "wikilink") of the resulting [data
item](/data_item "wikilink") is the [values
unit](/values_unit "wikilink") of [data item](/data_item "wikilink")
*a*.

## description

bitor is a bitwise operation.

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

`attribute`<uint8>` bitorAB (ADomain) := `**`bitor`**`(A, B);`

|      |     |          |             |
|------|-----|----------|-------------|
| A    | B   |          | **bitorAB** |
| 0    | 2   | **2**    |             |
| 1    | 2   | **3**    |             |
| 2    | 2   | **2**    |             |
| 3    | 2   | **3**    |             |
| null | 2   | **null** |             |

*ADomain, nr of rows = 5
*

## see also

-   [bitand](/bitand "wikilink")
-   [complement](/complement "wikilink")
-   [and](/and "wikilink") (&&)