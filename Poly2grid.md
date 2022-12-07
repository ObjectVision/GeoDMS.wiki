---
title: Poly2grid
permalink: /Poly2grid/
---

*[Geometric functions](/Geometric_functions "wikilink") poly2grid*

[left](/File:Poly2grid_w400.png "wikilink")

## syntax

-   poly2grid(*polygon_data_item*, *gridunit*)

## definition

The poly2grid function results in **[grid](/grid "wikilink") [data
item](/data_item "wikilink") with a [relation](/relation "wikilink") to
the [domain unit](/domain_unit "wikilink")** of the *polygon_data_item*

The resulting [data item](/data_item "wikilink") has:

-   as [values unit](/values_unit "wikilink") the [domain
    unit](/domain_unit "wikilink") of the *polygon_data_item*
    [argument](/argument "wikilink")
-   as [domain unit](/domain_unit "wikilink") the *gridunit*
    [argument](/argument "wikilink")

## description

Since 7.020 the poly2grid function is based on a similar function in
GDAL. The explicit gdal_poly2grid function with the same signature is a
synonym for the poly2grid function since 7.020.

Between the versions 6.025 and 7.020, the poly2grid function used a GDI
function to convert data items of polygon domains to grid domains. This
function is still available as gdi_poly2grid, with the same signature as
poly2grid. The function is faster than the new function based on GDAL,
but can result in invalid results on some graphic devices supporting a
limited set of colors.

In versions before 6.025 the point_in_polygon function was used for this
purpose. This is still possible, but it is advised to use the poly2grid
function instead as it is much faster.

In earlier versions, a third argument was used, the *subPixelFactor*.A
higher value meant more accurate results, but also more processing time.
From version 7.020 on, with the implementation of the GDAL function, a
value of one for this *subPixelfactor* already results in accurate
results. This third [argument](/argument "wikilink") has become
obsolete.

## applies to

-   [attribute](/attribute "wikilink") *polygon_data_item* with a
    wpoint, spoint, upoint, ipoint, fpoint or dpoint [value
    type](/value_type "wikilink")
-   [unit](/unit "wikilink") *gridunit* with a wpoint, spoint upoint,
    ipoint, fpoint, dpoint [value type](/value_type "wikilink")

## conditions

1.  The [composition](/composition "wikilink") type of the
    *polygon_data_item* needs to be polygon.
2.  The [domain unit](/domain_unit "wikilink") of the
    *polygon_data_item* must be of [value type](/value_type "wikilink")
    uint32.

## complexity

The complexity of the poly2grid function for one polygon is O(n\* log(n)
+ x), with:

-   n: number of points of the polygon.
-   x: number of pixels to be drawn.

This implies the number of points per polygon is an important factor in
the calculation speed of the function.

Simplifying polygons can help to improve the calculation speed. At the
moment, simplifying polygons is not supported by the
[GeoDMS](/GeoDMS "wikilink"), but can be performed in other GIS
software, like QGIS.

## since version

6.025

## example

[`attribute`](/attribute "wikilink")

DistrictGrid (gridunit/gridcel_10m) :=
**poly2grid**(Source/District/border, gridunit/gridcel_10m, 1);

## more info

see also the example [Polygon_to_grid](/Polygon_to_grid "wikilink")