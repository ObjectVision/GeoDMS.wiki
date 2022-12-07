---
title: Grid functions
permalink: /Grid_functions/
---

Grid [Operators and functions](/Operators_and_functions "wikilink")
functions are used to calculate with [data items](/data_item "wikilink")
of [grid (two-dimensional) domains](/Grid_Domain "wikilink"), explicitly
using the two-dimensional structure of data in
[grids](/grid "wikilink"), like [potential](/potential "wikilink") or
[district](/district "wikilink")

-   [dist2](/dist2 "wikilink") - *the distances in a grid towards a
    point data item*
-   [griddist](/griddist "wikilink") - *impedance in a grid towards the
    nearest point in a pointset, summing the resistances of the shortest
    path to the nearest point*

<!-- -->

-   [potential](/potential "wikilink") - *a neighborhood operation to
    sum the values of neighbouring cells in a grid, based on a kernel*
-   [proximity](/proximity "wikilink") - *a neighborhood operation to
    get the maximum value of neighbouring cells in a grid, based on a
    kernel*
-   [diversity](/diversity "wikilink") - *the number of different
    occurences in the neighbourhood of each cell in a grid*

<!-- -->

-   [district](/district "wikilink") - *adjacent (horizontal & vertical,
    not diagonal) grid cell values with the same values*
-   [district_8](/district_8 "wikilink") - *adjacent (horizontal &
    vertical & diagonal) grid cell values with the same values*

<!-- -->

-   [raster_merge](/raster_merge "wikilink") - *to merge data from
    smaller to larger grids, e.g. to combine country grids to a European
    grid*