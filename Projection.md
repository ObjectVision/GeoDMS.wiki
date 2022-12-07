---
title: Projection
permalink: /Projection/
---

## definition

Projection information is a set of parameters, defining the relation
between a local grid and a [geographical coordinate
system](https://en.wikipedia.org/wiki/Geographic_coordinate_system).

For multiple [grid file formats](/Grid_data "wikilink") the projection
information is read from the grid files or accompanying [world
files](https://en.wikipedia.org/wiki/World_file) (a GeoTiff file for
example often has this information stored in a .tfw file in the same
folder).

The projection information can also be explicit y configured in the
[GeoDMS](/GeoDMS "wikilink") configuration, see: [Geographic grid
domains](/Grid_Domain "wikilink").

The projection is presented in the [GeoDMS GUI](/GeoDMS_GUI "wikilink")
\> Detail Pages \> General \> Projection for the [geographic domain
unit](/Grid_Domain "wikilink") and all
[attributes](/attribute "wikilink") with this [unit](/unit "wikilink")
as [domain unit](/domain_unit "wikilink").

## contents

Projection information consists of the following set of parameters, see
also [Geography Grid](/Grid "wikilink").

-   pixel size in the x-direction in map units, often positive
-   pixel size in the y-direction in map units, often negative
-   x-coordinate of the center of the upper left pixel
-   y-coordinate of the center of the upper left pixel

A world file can also contains rotation information, this is not used in
the [GeoDMS](/GeoDMS "wikilink").