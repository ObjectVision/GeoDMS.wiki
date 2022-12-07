---
title: Concatenation (+)
permalink: /Concatenation_(+)/
---

*[String functions](/String_functions "wikilink") concatenation (+)*

## syntax

-   add(*string_dataitem_a*,*string_dataitem_b*)
-   *string_dataitem_a* + *string_dataitem_b*

## definition

add(*string_dataitem_a*,*string_dataitem_b*) or *string_dataitem_a* +
*string_dataitem_b* + ... results in the element-by-element
[**concatenation**](https://en.wikipedia.org/wiki/Concatenation) of
corresponding string values of [arguments](/argument "wikilink"):
*string_dataitem_a* and *string_dataitem_b*.

## description

The [+ operator](/add "wikilink") is also in use for numeric additions.
String concatenations differ from normal additions, they are not
commutative (a + b is not equal to b + a).

## applies to

-   [data items](/data_item "wikilink") with string [value
    type](/value_type "wikilink")

## conditions

The [domain units](/domain_unit "wikilink") of all
[arguments](/argument "wikilink") must match or be
[void](/void "wikilink") (string
[literals](https://en.wikipedia.org/wiki/Literal_(computer_programming))
and [parameters](/parameter "wikilink") can be concatenated with any
string [data item](/data_item "wikilink")).

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<string>` AandB (ADomain) := A `**`+`**` B;`

|                    |                     |                                     |           |
|--------------------|---------------------|-------------------------------------|-----------|
| A                  | B                   |                                     | **AandB** |
| 'Test'             | 'Test2'             | **'TestTest2**'                     |           |
| '88hallo99'        | null                | **null**                            |           |
| '+)'               | '-'                 | **'+)-**'                           |           |
| 'twee woorden'     | 'drie woorden test' | **'twee woordendrie woorden test**' |           |
| ' test met spatie' | ' _woord'          | **' test met spatie _woord'**      |           |

*ADomain, nr of rows = 5*

## see also

-   [add](/add "wikilink")