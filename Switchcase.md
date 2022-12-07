---
title: Switchcase
permalink: /Switchcase/
---

*[Logical functions](/Logical_functions "wikilink") switchcase*

## syntax

-   switch(*case1*(*condition*,
    *value*),..,*casen*(*condition*,*value*),*othervalue*)

## definition

Switch case results in **different values depending on conditions**,
specified as different cases. Each case is specified with the syntax:
case(*condition*, *value*). Cases are separated by commas.

The last specified value (without condition) must be configured for the
values that do not meet any condition (case other).

## description

The switch case function is comparable to the select case function in
Visual Basic.

Use the [iif](/iif "wikilink") function if only one case (and the case
other) is needed.

## applies to

-   *condition* [data item](/data_item "wikilink") with bool [value
    type](/value_type "wikilink")
-   *value* [subexpressions](/subexpressions "wikilink")

## conditions

1.  The [domain unit](/domain_unit "wikilink") of the *conditions*,
    *values* and the resulting [data item](/data_item "wikilink") must
    match or be void
    ([literals](https://en.wikipedia.org/wiki/Literal_(computer_programming))
    or [parameters](/parameter "wikilink") can be combined with [data
    items](/data_item "wikilink") of any
    [domain](/domain_unit "wikilink")).
2.  The [values unit](/values_unit "wikilink") of the *values* and the
    resulting [data item](/data_item "wikilink") must match.

## since version

5.15

## example

`attribute`<string>` switchA (ADomain) :=`
`   `**`switch`**`(`
`         `**`case`**`(Source/floatA <  Source/floatB,   'A < B')`
`       , `**`case`**`(Source/floatA >  Source/floatB,   'A > B')`
`       , `**`case`**`(Source/floatA == Source/floatB, 'A = B')`
`      , 'Missing'`
`   );`

|            |            |               |             |
|------------|------------|---------------|-------------|
| A(float32) | B(float32) |               | **switchA** |
| 0          | 2          | **'A \< B**'  |             |
| 1          | 2          | **'A \< B**'  |             |
| 2          | 2          | **'A = B**'   |             |
| 3          | 2          | **'A \> B**'  |             |
| null       | 2          | **'Missing**' |             |

*ADomain, nr of rows = 5*

## see also

-   [iif](/iif "wikilink") ( ? : )