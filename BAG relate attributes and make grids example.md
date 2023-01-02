---
title: BAG relate attributes and make grids example
permalink: /BAG_relate_attributes_and_make_grids_example/
---

*[Configuration examples](/Configuration_examples "wikilink") BAG relate
attributes and make grids*

## introduction

This script uses a [BAG](/BAG "wikilink") snapshot, made with the [BAG
Toolkit 2.2](/BAG_Toolkit_2.2 "wikilink") and presents examples on

-   how to relate [attributes](/Attribute "wikilink") between different
    [BAG](/BAG "wikilink") objects
-   how to make [grid](/grid "wikilink") maps with
    [potential](/potential "wikilink") calculations.

In the download you will find a configuration and an example BAG
snapshot data set for the municipality of Nieuwegein. *Disclaimer: This
dataset is only to be used for example purposes.*

Change the *SnapshotBaseDir* [parameter](/parameter "wikilink") (in the
root file of the configuration) to refer to another (national) shapshot.

## contents

The example has two sections:

1\) in the [container](/container "wikilink"): *RelateerAttributen,* you
will find examples of how [attributes](/Attribute "wikilink") are
related to the vbo and pand [domain units](/Domain_unit "wikilink"). The
configuration contains:

-   simple examples, like how to relate the building years from panden
    to the vbo's related to these panden
-   more complex examples like how to relate adres ranges to panden.

2\) In the [container](/container "wikilink"): *AttributenNaarGrid*, you
will find examples on how to visualise
[continous](/Numerical "wikilink") (vbo surfaces) or
[categorical](/Numerical "wikilink") data (building year classes) in
grids of 250, 100 and 25 meter. It also includes focal statistics
([potential](/potential "wikilink") calculations) with kernels of 3\*3,
5\*5 and 25\*25 cells.

## download

-   [configuration/data](https://www.geodms.nl/downloads/GeoDMS_Academy/geodms_academy_bag_relate_and_grid_attributes_20210524.zip)

## concepts

-   [BAG](/BAG "wikilink")
-   [grid/raster
    analysis](https://geogra.uah.es/patxi/gisweb/GISModule/GIST_Raster.htm)

## functions

-   [poly2grid](/poly2grid "wikilink")
-   [potential](/potential "wikilink")
-   [point in polygon](/point_in_polygon "wikilink")
-   [rlookup](/rlookup "wikilink")
-   [invert](/invert "wikilink")
-   [gridset](/gridset "wikilink")
-   [dist2](/dist2 "wikilink")
-   [centroid](/centroid "wikilink")
-   [for each](/for_each "wikilink")
-   [sum](/sum "wikilink"), [min](/min "wikilink"),
    [max,](/Max "wikilink") [first,](/First "wikilink")
    [modus](/modus "wikilink"), [pcount](/pcount "wikilink")
-   [AsList](/AsList "wikilink")
-