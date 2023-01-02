---
title: Matrix covariance
permalink: /Matrix_covariance/
---

*[Matrix functions](/Matrix_functions "wikilink")
matr(ix)_(co)var(iance)*

## syntax

-   matr_var(*point_att*, *result_domain*)

## definition

The matr_var(*point_att*, *result_domain*) function calculates the
**[covariance matrix](https://en.wikipedia.org/wiki/Covariance_matrix)**
of the *point_att*, with as resulting domain: *result_domain*.

The [value type](/value_type "wikilink") of the resulting
[attribute](/attribute "wikilink") is the same as the [value
type](/value_type "wikilink") of the *point_att*.

## applies to

-   [attribute](/attribute "wikilink") *point_att* with float32 or
    float64 [value type](/value_type "wikilink")

## conditions

1.  The [value type](/value_type "wikilink") of *point_att* and of the
    result [attribute](/attribute "wikilink") need to match.
2.  The [domain unit](/domain_unit "wikilink") of the *point_att*
    [attribute](/attribute "wikilink") must be a Point [value
    type](/value_type "wikilink") of the group CanBeDomainUnit.
3.  The *result_domain* [argument](/argument "wikilink") must be a
    [unit](/unit "wikilink") of with a Point [value
    type](/value_type "wikilink") of the group CanBeDomainUnit and match
    with the result of the matrix covariance calculation in terms of
    number or rows/columns.

## since version

7.184

## example

[`attribute`](/attribute "wikilink")<float32>` covariance (GridDomain) := `**`matr_var`**`(src, GridDomain);`

|     |
|-----|
| src |
| 1   |
| 3   |

*GridDomain, nr of rows = 2, nr of cols = 2*

|                |
|----------------|
| **covariance** |
| 10             |
| 14             |

*GridDomain, nr of rows = 2, nr of cols = 2*