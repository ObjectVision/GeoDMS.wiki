---
title: Matrix inverse
permalink: /Matrix_inverse/
---

*[Matrix functions](/Matrix_functions "wikilink") matr(ix)_inv(erse)*

## syntax

-   matr_inv(*point_att*)

## definition

The matr_inv(*point_att*) function calculates the **[invertible
matrix](https://en.wikipedia.org/wiki/Invertible_matrix)** of the
*point_att* [argument](/argument "wikilink") with the same resulting
[domain](/domain_unit "wikilink") as of the *point_att*
[argument](/argument "wikilink").

The [value type](/value_type "wikilink") of the resulting
[attribute](/attribute "wikilink") is the same as the [value
type](/value_type "wikilink") of the *point_att*
[argument](/argument "wikilink").

## applies to

-   [attribute](/attribute "wikilink") *point_att* with float32 or
    float64 [value type](/value_type "wikilink")

## conditions

1.  The [value type](/value_type "wikilink") of *point_att* and of the
    resulting [attribute](/attribute "wikilink") need to match.
2.  The [domain unit](/domain_unit "wikilink") of *point_att* and the
    resulting [attribute](/attribute "wikilink") must match and be a
    Point [value type](/value_type "wikilink") of the group
    CanBeDomainUnit.

## since version

7.184

## example

[`attribute`](/attribute "wikilink")` `<float32>` invertible (GridDomain) := `**`matr_inv`**`(src);`

|     |
|-----|
| src |
| 1   |
| 3   |

*GridDomain, nr of rows = 2, nr of cols = 2*

|                |
|----------------|
| **invertible** |
| -2             |
| 1.5            |

*GridDomain, nr of rows = 2, nr of cols = 2*