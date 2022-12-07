---
title: Sub
permalink: /Sub/
---

*[Arithmetic functions](/Arithmetic_functions "wikilink") subtract(-)*

## syntax

-   sub(*a, b*)
-   *a* - *b*

## definition

sub(*a*, *b*) or a - b results in the element-by-element
[**subtraction**](http://en.wikipedia.org/wiki/Subtraction) of the
values of [data item](/data_item "wikilink") *b* from the corresponding
values of [data item](/data_item "wikilink") *a*.

## applies to

[Data items](/data_item "wikilink") with Numeric or Point [value
type](/Value_Type "wikilink")

## conditions

1.  [Domain units](/Domain_unit "wikilink") of the
    [arguments](/argument "wikilink") must match or be void
    ([literals](http://en.wikipedia.org/wiki/Literal_(computer_programming))
    or [parameters](/parameter "wikilink") can be subtracted from data
    [data items](/data_item "wikilink") of any
    [domain](/domain_unit "wikilink")).
2.  [Arguments](/argument "wikilink") must have matching:
    -   [value type](/Value_Type "wikilink")
    -   [metric](/metric "wikilink")

## since version

5.15

## example

`1`*`.`*` attribute`<float32>` AminB (ADomain) := `**`sub(`**`A, B`**`)`**`;`
`2. attribute`<float32>` AminB (ADomain) := A `**`-`**`B;`

|     |      |          |           |
|-----|------|----------|-----------|
| A   | B    |          | **AminB** |
| 0   | 1    | \-**1**  |           |
| 1   | -1   | **2**    |           |
| -2  | 2    | **-4**   |           |
| 3.6 | 1.44 | **2.16** |           |
| 999 | 111  | **888**  |           |

*ADomain, nr of rows = 5*

## See also

-   [Sub (polygon difference)](/Sub_(difference) "wikilink")