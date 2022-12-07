---
title: Diversity
permalink: /Diversity/
---

*[Grid functions](/Grid_functions "wikilink") diversity*

## syntax

-   diversity(*grid_data_item*, *radius*, *square_or_circle*)

## definition

diversity(*grid_data_item*, *radius*, *square_or_circle*) results in a
new [attribute](/attribute "wikilink") with the **number of different
occurences** in the neighbourhood of each cell of the *grid_data_item*.

The [argument](/argument "wikilink") *radius* defines the neighbourhood
size, in number of cells.

The [argument](/argument "wikilink") *square_or_circle* indicates if a
square (value 0) or a circle (value 1) is used to define the shape of
the neighbourhood.

The resulting item has the same [domain unit](/domain_unit "wikilink")
as the *grid_data_item* and a uint8 or unit32 [value
type](/value_type "wikilink") (based on the [value
type](/value_type "wikilink") of the *grid_data_item*).

## applies to

-   [attribute](/attribute "wikilink") *grid_data_item* with uint8 or
    uint32 [value type](/value_type "wikilink")
-   [parameter](/parameter "wikilink") or
    [literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
    *radius* with uint16 [value type](/value_type "wikilink")
-   [parameter](/parameter "wikilink") or
    [literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
    *square_or_circle* with uint16 [value type](/value_type "wikilink")

## conditions

The [domain unit](/domain_unit "wikilink") of the *grid_data_item*
[argument](/argument "wikilink") must be a Point value type of the group
CanBeDomainUnit.

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<uint32>` diversity (GridDomain) := `**`diversity`**`(sourcegrid, 2w, 1w);`

|            |
|------------|
| sourcegrid |
| null       |
| 0          |
| 0          |
| 1          |
| 0          |

*GridDomain, nr of rows = 5, nr of cols = 5*

|                   |
|-------------------|
| **diversitygrid** |
| **1**             |
| **3**             |
| **4**             |
| **3**             |
| **2**             |

*GridDomain, nr of rows = 5, nr of cols = 5*