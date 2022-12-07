---
title: Any
permalink: /Any/
---

[Aggregation functions](/Aggregation_functions "wikilink") any

## syntax

-   any(*a*)
-   any(*a*, *relation*)

## definition

1.  any(*a*) results in a boolean [parameter](/parameter "wikilink"),
    with the value True if **any** value of boolean
    [attribute](/attribute "wikilink") *a* is True and the value False
    in all other cases.
2.  any(*a*, *relation*) results in a boolean
    [attribute](/attribute "wikilink"), with the values True if **any**
    value of boolean [attribute](/attribute "wikilink") *a* is True and
    as values False in all other cases, grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").

## applies to

-   [attribute](/attribute "wikilink") *a* with bool [value
    type](/value_type "wikilink")
-   *[relation](/relation "wikilink")* with [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## conditions

The [domain](/domain_unit "wikilink") of
[arguments](/argument "wikilink") *a* and *relation* must match.

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<bool>` anyA := `**`any`**`(A); result = True`
[`parameter`](/parameter "wikilink")<bool>` anyB := `**`any`**`(B); result = True`
[`parameter`](/parameter "wikilink")<bool>` anyC := `**`any`**`(C); result = False`

|          |           |           |
|----------|-----------|-----------|
| **A**    | **B**     | **C**     |
| **True** | **True**  | **False** |
| **True** | **False** | **False** |
| **True** | **True**  | **False** |
| **True** | **False** | **False** |
| **True** | **True**  | **False** |

*ADomain, nr of rows = 5*

## see also

-   [all](/all "wikilink")