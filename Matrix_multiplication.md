---
title: Matrix multiplication
permalink: /Matrix_multiplication/
---

*[Matrix functions](/Matrix_functions "wikilink")
matr(ix)_mul(tiplication)*

## syntax

-   matr_mul(*left_att*, *right_att*, *result_domain*)

## definition

The matr_mul(*left_att*, *right_att*, *result_domain*) function
calculates the **[matrix
product](https://en.wikipedia.org/wiki/Matrix_multiplication)** of the
*left_att* and *right_att* [attributes](/attribute "wikilink") with as
resulting [domain](/domain_unit "wikilink"): *result_domain*.

The [value type](/value_type "wikilink") of the resulting
[attribute](/attribute "wikilink") is the the [value
type](/value_type "wikilink") of *left_att* and *right_att*
[arguments](/argument "wikilink")

## applies to

-   [attributes](/attribute "wikilink") *left_att* and *right_att* with
    float32 or float64 [value type](/value_type "wikilink")

## conditions

1.  The [value type](/value_type "wikilink") of *left_att*, *right_att*
    and resulting [attribute](/attribute "wikilink") need to match.
2.  The [domain unit](/domain_unit "wikilink") of the *left_att*,
    *right_att* attribute must be a Point [value
    type](/value_type "wikilink") of the group CanBeDomainUnit.
3.  The *result_domain* [argument](/argument "wikilink") must be a
    [unit](/unit "wikilink") of with a Point [value
    type](/value_type "wikilink") of the group CanBeDomainUnit and match
    with the result of the matrix product calculation in terms of number
    or rows/columns.

## since version

7.184

## example

[`attribute`](/attribute "wikilink")<float32>` product (GridDomain) := `**`matr_mul`**`(left, right, GridDomain);`

|      |
|------|
| left |
| 1    |
| 3    |

*GridDomain, nr of rows = 2, nr of cols = 2*

|       |
|-------|
| right |
| 100   |
| 300   |

*GridDomain, nr of rows = 2, nr of cols = 2*

|                             |
|-----------------------------|
| **product**                 |
| 700 (1 \* 100 + 2 \* 300)   |
| 1.500 (3 \* 100 + 4 \* 300) |

*GridDomain, nr of rows = 2, nr of cols = 2*