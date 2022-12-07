---
title: All
permalink: /All/
---

*[Aggregation functions](/Aggregation_functions "wikilink") all*

## syntax

-   all(*a*)
-   all(*a*, *relation*)

## definition

-   all(*a*) results in a boolean [parameter](/parameter "wikilink"),
    with the value True if **all** values of boolean [data
    item](/data_item "wikilink") *a* are True and the value False in all
    other cases.
-   all(*a*, *relation*) results in a boolean
    [attribute](/attribute "wikilink"), with the values True if **all**
    values of boolean [data item](/data_item "wikilink") *a* are True
    and the values False in all other cases, grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").

## applies to

-   [attribute](/attribute "wikilink") a with bool [value
    type](/value_type "wikilink")
-   *[relation](/relation "wikilink")* with [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## conditions

The [domain unit](/domain_unit "wikilink") of
[arguments](/argument "wikilink") *a* and *relation* must match.

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<bool>` allA := `**`all`**`(A); result = True`
[`parameter`](/parameter "wikilink")<bool>` allB := `**`all`**`(B); result = False`
[`parameter`](/parameter "wikilink")<bool>` allC := `**`all`**`(C); result = False`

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

-   [any](/any "wikilink")