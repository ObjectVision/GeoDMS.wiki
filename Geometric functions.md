---
title: Geometric functions
permalink: /Geometric_functions/
---

Geometric [functions](/Operators_and_functions "wikilink") calculate
with geometries (coordinates) of [points](/point "wikilink"),
[arcs](/arc "wikilink") or [polygons](/polygon "wikilink")

## point

-   [point](/point() "wikilink") - *make a point attribute based on an X
    and Y attribute*
-   [PointRow](/PointRow "wikilink") *- get the row numbers of a point
    attribute*
-   [PointCol](/PointCol "wikilink") *- get the column numbers of a
    point attribute*
-   [dist(ance)](/dist "wikilink") - *calculate the distance between two
    point sets*
-   [sq(ua)r(e)dist(ance)](/sqrdist "wikilink") - *calculate the square
    distance between two arrays of points*
-   [bg_buffer_point](/bg_buffer_point "wikilink") *- creates a buffer
    polygon for each point in a pointset*

## polygon

-   [area](/area "wikilink") - *the surface of each polygon*
-   [centroid](/centroid "wikilink")
-   [centroid_or_mid](/centroid_or_mid "wikilink") - *the centroid if it
    is located within a polygon or else a mid-point of a polygon.*
-   [poly2grid](/poly2grid "wikilink") - *a grid representation of
    polygons*
-   [lower_bound](/lower_bound "wikilink") - *the lowest X and Y values
    of the points in each polygon*
-   [upper_bound](/upper_bound "wikilink") - *the highest X and Y values
    of the points in each polygon*
-   [center_bound](/center_bound "wikilink") - *the* *center X and Y
    values of the points in each polygon*
-   [overlay_polygon
    (intersect)](/overlay_polygon_(intersect) "wikilink") - *domain unit
    with the intersecting part of each polygon*
-   [split_polygon](/split_polygon "wikilink") - *domain unit with all
    single polygons*
-   [polygon_inflated](/polygon_inflated "wikilink") - *increases each
    polygon*
-   [polygon_deflated](/polygon_deflated "wikilink") - *decreases each
    polygon*
-   [polygon_connectivity](/polygon_connectivity "wikilink") - *domain
    unit with the connected polygons*
-   [sub (difference)](/sub_(difference) "wikilink") - *a cutout of a
    polygon in another polygon*
-   [mul (overlap)](/mul_(overlap) "wikilink") - the *overlap of two
    arrays of polygons*
-   [add (union)](/add_(union) "wikilink") - *the element by element
    union of two polygons*
-   [union_polygon (dissolve)](/union_polygon_(dissolve) "wikilink") -
    *remove lines of adjacent polygons*
-   [partitioned_union_polygon (dissolve by
    attribute)](/partitioned_union_polygon_(dissolve_by_attribute) "wikilink") -
    *remove lines of adjacent polygons, grouped by a relation*
-   [bg_simplify_polygon](/bg_simplify_polygon "wikilink") - *simplify
    the geometry of a polygon*
-   [bg_buffer_multi_polygon](/bg_buffer_multi_polygon "wikilink") -
    *creates a buffer polygon for each polygon*

## points/arcs

-   [dyna_point](/dyna_point "wikilink")/dyna_point_with_ends -
    *configures a point set for an arc on an equal distance*
-   [dyna_segment](/dyna_segment "wikilink")/dyna_segments_with-ends -
    'configures a segment set for an arc on an equal distance'

## points/polygons

-   [point_in_polygon](/point_in_polygon "wikilink") - *index number of
    the polygon in which a point is located*
-   [point_in_ranked_polygon](/point_in_ranked_polygon "wikilink") -
    *index number of the polygon in which a point is located, using a
    ranking in case a polygon is located in multiple polygons*
-   [point_in_all_polygons](/point_in_all_polygons "wikilink") -
    *relation between index numbers of the polygons in which points are
    located*
-   [sequence2points](/sequence2points "wikilink") - *all vertices of
    each arc/polygon as separate points*
-   [points2sequence](/points2sequence "wikilink") - constructs
    *arc/polygon from vertices*

## arc/polygon

-   [arc_length](/arc_length "wikilink")
-   [arc2segm](/arc2segm "wikilink") *- divides an arc/polygon data item
    into segments*
-   [bg_simplify_linestring](/bg_simplify_linestring "wikilink") *-
    simplifies the geometry of an arc*
-   [bg_buffer_linestring](/bg_buffer_linestring "wikilink") *- creates
    a buffer polygon for each arc*
-   [bg_buffer_multi_point](/bg_buffer_multi_point "wikilink") *-
    creates a buffer polygon for each coordinate of the arc/polygon*

## points/arcs/polygons

-   [RD2LatLongWgs84](/RD2LatLongWgs84 "wikilink")
-   [LatLongWgs842RD](/LatLongWgs842RD "wikilink")
-   [RD2LatLongGE](/RD2LatLongGE "wikilink")
-   [RD2LatLongEd50](/RD2LatLongEd50 "wikilink")
-   [RD2LatLong](/RD2LatLong "wikilink")