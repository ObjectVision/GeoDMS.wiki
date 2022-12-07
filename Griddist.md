---
title: Griddist
permalink: /Griddist/
---

*[Grid functions](/Grid_functions "wikilink") griddist*

## syntax

-   griddist(*resistance*, *destpoint_grid_rel*, *startvalues*)

## definition

griddist(*resistance*, *destpoint_grid_rel*, *startvalues*) results in
an**[impedance](/impedance "wikilink")** value for each cell of a
[grid](/grid "wikilink") towards the nearest point in a pointset,
summing the *resistance* of each cell part of the shortest path to the
nearest point.

The function has three [arguments](/argument "wikilink"):

-   *resistance*, an [attribute](/attribute "wikilink") of a [grid
    domain](/Grid_Domain "wikilink") with the resistance value for each
    cell (e.g. based on slope or land use type);
-   *destpoint_grid_rel*, a [relation](/relation "wikilink") from the
    pointset towards the [grid domain](/Grid_Domain "wikilink"). The
    pointset contains the destination locations, to which
    [impedances](/impedance "wikilink") are calculated. See [Point 2
    Grid](/Point_2_Grid "wikilink") for how to configure such a
    relation.
-   *startvalues*, the initial [impedance](/impedance "wikilink") values
    for the point set.

The resulting values unit of the [impedance](/impedance "wikilink") item
has a float32 or float64 [value type](/value_type "wikilink"), based on
the [value type](/value_type "wikilink") of the *resistance* and
*startvalues* [arguments](/argument "wikilink").

The resulting [domain unit](/domain_unit "wikilink") is the [domain
unit](/domain_unit "wikilink") of the *resistance* argument.

## description

The griddist function is often used to calculate off road travel
resistances, where e.g. the land use type and the slope have an
important influence on the travel time/costs.

## conditions

-   The [values unit](/values_unit "wikilink") of the
    [arguments](/argument "wikilink") *resistance* and *startvalues*
    must match.
-   The [domain unit](/domain_unit "wikilink") of the
    [arguments](/argument "wikilink") *destpoint_gridid* and
    *startvalues* must match.

## since version

5.85

Not Yet Implemented:

-   an aspect ratio is required to make griddist useful on a non-square
    rectangular raster
-   a row specific aspect ratio is required to make griddist useful on a
    lat-long raster
-   a cell specific (2x2) metric is required to make griddist useful on
    a generic projection..

## example

[`attribute`](/attribute "wikilink")<gridDomain>` GridDomain_rel (destination);`
[`attribute`](/attribute "wikilink")<float64>`    griddist       (GridDomain) := `**`griddist`**`(resistance, GridDomain_rel, const(0.0, destination));`

|            |
|------------|
| resistance |
| 1          |
| 2          |
| 2          |
| 5          |
| 2          |

*GridDomain, nr of rows = 5, nr of cols = 5*

|                |
|----------------|
| GridDomain_rel |
| {1, 1}         |
| {1, 3}         |
| {4, 1}         |
| {4, 4}         |

*domain destination, nr of rows = 4*

|              |
|--------------|
| **griddist** |
| **1.71**     |
| **2.50**     |
| **3.54**     |
| **4.95**     |
| **2**        |

*GridDomain, nr of rows = 5, nr of cols = 5*