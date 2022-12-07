---
title: Const
permalink: /Const/
---

*[Constant functions](/Constant_functions "wikilink") const*

## syntax

-   const(*value*, *domainunit*)
-   const(*value*, *domainunit*, *valuesunit*)

## definition

const(*value*, *domainunit*) or const(*value*, *domainunit*,
*valuesunit*) results in an [attribute](/attribute "wikilink") with the
first [argument](/argument "wikilink") ***value* as constant value** for
each entry of the [*domainunit*](/domain_unit "wikilink") (second
[argument](/argument "wikilink")).

The *valuesunit* can be configured with the *value*
[argument](/argument "wikilink") or explicitly as third
[argument](/argument "wikilink").

## description

-   const(*0* , *domain*) is synonym for const(*0*,*domain*,*unit32*).
-   const(*0f* , *domain*) or const(*float32(0)*,*domain*) is synonym
    for const(*0*,*domain*,*float32*).
-   const(*3\[m\]*, *domain*) is synonym for const (*3*, *domain*, m).

## applies to

-   [literal](https://en.wikipedia.org/wiki/Literal) *value* with
    Numeric, Point, uint2, uint4, bool or string [value
    type](/value_type "wikilink")
-   [unit](/unit "wikilink") [domainunit](/domain_unit "wikilink") with
    [value type](/value_type "wikilink") of group CanBeDomainUnit
-   [unit](/unit "wikilink") [valuesunit](/values_unit "wikilink") with
    Numeric, Point, uint2, uint4, bool or string [value
    type](/value_type "wikilink")

## conditions

The [value type](/value_type "wikilink") of
[argument](/argument "wikilink") *value* needs to match with the [value
type](/value_type "wikilink") of the *valuesunit*
[argument](/argument "wikilink").

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<uint8>`  Uint8Att  (ADomain) := `**`const`**`(1b, ADomain);`
[`attribute`](/attribute "wikilink")<string>` stringAtt (ADomain) := `**`const`**`('const', ADomain, string);`

|              |               |
|--------------|---------------|
| **Uint8Att** | **stringAtt** |
| **1**        | **'const**'   |
| **1**        | **'const**'   |
| **1**        | **'const**'   |
| **1**        | **'const**'   |
| **1**        | **'const**'   |

*ADomain, nr of rows = 5*