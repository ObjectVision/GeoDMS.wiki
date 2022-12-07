---
title: Grid
permalink: /Grid/
---

## introduction

A grid is a two-dimensional data structure. A grid contains cells,
defined by a row and a column number.

For images/pictures (think e.g. of bitmaps) only local row and column
numbers are relevant.

In a [GIS](https://en.wikipedia.org/wiki/Geographic_information_system)
environment, a grid often represents a part of the world. Projection
information is needed on how to interpret grid rows and columns in world
coordinates, see paragraph: Geographic grids.

## grid functions

Most [functions](/Operators_and_functions "wikilink") in the
[GeoDMS](/GeoDMS "wikilink") work on [data items](/data_item "wikilink")
of one (table) of two (grid) dimensional
[domains](/domain_unit "wikilink").

There is group of functions that explicitly use the two-dimensional
structure of data in grids, for instance to calculate nearby relations.
This group is called [grid functions](/grid_functions "wikilink").

## geographic grids

The [GeoDMS](/GeoDMS "wikilink") can calculate with and visualize
[Geographic](/Geography "wikilink") grid data.

To combine grids with other [grid](/grid_data "wikilink") or [vector
data](/vector_data "wikilink"), they need refer to the same
[geographical coordinate
system](https://en.wikipedia.org/wiki/Geographic_coordinate_system).

[Grid data](/Grid_data "wikilink") is related to a [geographical
coordinate
system](https://en.wikipedia.org/wiki/Geographic_coordinate_system) by
it's [domain unit](/domain_unit "wikilink") (grid domain). This [grid
domain](/Grid_Domain "wikilink") therefore needs to be aware of:

-   the unit of the geographical coordinate system
-   the projection information on how to interpret the relation of the
    grid domain (local coordinates) with the geographical coordinate
    system.

The following picture shows the relevant parameters of the
[projection](/projection "wikilink") information:

[grid
domain\|link=Special:FilePath/Grid_domain.png](/Image:grid_domain.png "wikilink")

This [projection](/projection "wikilink") information need to be
configured as [expression](/expression "wikilink") of the geographic
grid domain unit. The parameters needed for this relation are (example
values from grid domain in the RuimteScanner):

-   pixel size in the x-direction in map units: 100
-   pixel size in the y-direction in map units: -100
-   x-coordinate of the center of the upper left pixel: 10.000
-   y-coordinate of the center of the upper left pixel: 625.000

See [Configuration examples](/Configuration_examples "wikilink") grid
for more information on how to relate grids with other projections or
[vector data](/vector_data "wikilink") to a [grid](/Grid "wikilink")
domain and vice versa.

## topics

1.  [Grid Domain](/Grid_Domain "wikilink")
2.  [Grid Data](/Grid_Data "wikilink")
3.  [Base Grid](/Base_Grid "wikilink")