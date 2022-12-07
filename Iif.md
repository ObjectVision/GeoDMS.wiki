---
title: Iif
permalink: /Iif/
---

*[Logical functions](/Logical_functions "wikilink") iif ( ? : )*

## syntax

-   iif(*condition*, *then*, *else*)
-   *condition* ? *then* : *else*

## definition

iif(*condition*, *then*, *else*) or *condition* ? *then* : *else*
results in a [data item](/data_item "wikilink") with the result of the
[subexpression](/subexpressions "wikilink") **then if the condition is
true and of else if the condition is false**.

## description

The iif function results in a [data item](/data_item "wikilink") with
the same [domain](/domain_unit "wikilink") and [values
unit](/values_unit "wikilink") as the
[subexpressions](/subexpressions "wikilink") *then* and *else*.

iif statements can be nested, but it is advised to use the
[switchcase](/switchcase "wikilink") function for nested statements.

In the evaluation of an iif function, both *then* and *else*
[subexpressions](/subexpressions "wikilink") are calculated. Use an
[indirect expression](/Indirect_expressions "wikilink") if the
calculation of one of both [subexpressions](/subexpressions "wikilink")
is time consuming or illogical.

## applies to

-   *condition* [data item](/data_item "wikilink") with bool [value
    type](/value_type "wikilink")
-   *[subexpressions](/subexpressions "wikilink")* *then* and *else*

## conditions

1.  The [domain unit](/domain_unit "wikilink") of *condition*,
    subexpressions *then* and *else* and the resulting [data
    item](/data_item "wikilink") must match or be void
    ([literals](https://en.wikipedia.org/wiki/Literal_(computer_programming))
    or [parameters](/parameter "wikilink") can be combined with [data
    items](/data_item "wikilink") of any
    [domain](/domain_unit "wikilink")).
2.  The [values unit](/values_unit "wikilink") of
    [subexpressions](/subexpressions "wikilink") *then* and *else* and
    the resulting [data item](/data_item "wikilink") must match.

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<float32>` iifAgteB (ADomain) := `**`iif`**`(A >= B, 1f, 0f); `
[`attribute`](/attribute "wikilink")<float32>` iifAgteB (ADomain) := A >= B `**`?`**` 1f `**`:`**` 0f;  `

|                                                    |                                                    |                                               |                                                          |
|----------------------------------------------------|----------------------------------------------------|-----------------------------------------------|----------------------------------------------------------|
| A(<span style="font-style: normal">float32)</span> | <span style="font-style: normal">B(float32)</span> | <span style="font-style: normal"></span>      | <span style="font-style: normal">**iifAgt**</span>**eB** |
| <span style="font-style: normal">0</span>          | <span style="font-style: normal">2</span>          | <span style="font-style: normal">**0**</span> |                                                          |
| <span style="font-style: normal">1</span>          | <span style="font-style: normal">2</span>          | <span style="font-style: normal">**0**</span> |                                                          |
| <span style="font-style: normal">2</span>          | <span style="font-style: normal">2</span>          | <span style="font-style: normal">**1**</span> |                                                          |
| <span style="font-style: normal">3</span>          | <span style="font-style: normal">2</span>          | <span style="font-style: normal">**1**</span> |                                                          |
| <span style="font-style: normal">null</span>       | <span style="font-style: normal">2</span>          | <span style="font-style: normal">**0**</span> |                                                          |

*ADomain, nr of rows = 5*

## see also

-   [switchcase](/switchcase "wikilink")