---
title: Connect ne
permalink: /Connect_ne/
---

*[Network functions](/Network_functions "wikilink") connect_ne*

[left](/File:Connect_ne.png "wikilink")

## syntax

-   connect_ne(*arc_polygon_dataitem*, *arc_polygon_match_dataitem*,
    *point_dataitem*, *point_match_dataitem*)

## definition

The connect_ne functions works in a similar way as the second variant of
the **[connect](/connect "wikilink")** function, with the extra
condition that the values of the *arc_polygon_match_dataitem* **may not
match** with the values of the *point_match_dataitem*.

The figure shows an example of how this connect_ne function can be used.

With the connect function the blue star location would be connected to
the orange road. Assume this orange road is a highway, then a connection
should not be made to this road. The connect_ne can be used to connect
the blue star to the nearest road not being a highway.

## description

The [ value type](/_value_type "wikilink") of matching
[arguments](/argument "wikilink"): *arc_polygon_match_dataitem* and
*point_match_dataitem* need to be uint32. This means street names (as in
the example) first need to be converted to street [index
numbers](/index_numbers "wikilink"), see the example.

Points with [null](/null "wikilink") values for the
*point_match_dataitem* will always be connected to the nearest road
(even if the road has a [null](/null "wikilink") value in the
*arc_polygon_match_dataitem*).

To arcs/polygons with [null](/null "wikilink") values for the
*arc_polygon_match_dataitem*, no points will be connected (except for
points that are nearest to these roads and have a
[null](/null "wikilink") value as *point_match_dataitem*).

## applies to

-   [data item](/data_item "wikilink") *arc_polygon_dataitem* with
    [composition](/composition "wikilink") type arc or polygon. Be
    aware, if you connect points to polygons, always use a [split
    polygon](/split_polygon "wikilink") first of the polygon geometry to
    get rid of the connection lines in polygons between islands and
    lakes.
-   [data item](/data_item "wikilink") *point_dataitem* with fpoint or
    dpoint [value type](/value_type "wikilink")
-   [data items](/data_item "wikilink") *arc_polygon_match_dataitem* and
    *point_match_dataitem* with uint32 [value
    type](/value_type "wikilink").

## conditions

1.  The [value type](/value_type "wikilink") of the
    *arc_polygon_dataitem* and *point_dataitem*
    [arguments](/argument "wikilink") must match.
2.  The *arc_polygon_dataitem* and *arc_polygon_match_dataitem*
    [arguments](/argument "wikilink") need to have the same [domain
    unit](/domain_unit "wikilink")
3.  The *point_dataitem* and *point_match_dataitem*
    [arguments](/argument "wikilink") need to have the same [domain
    unit](/domain_unit "wikilink").

## since version

7.131

## example

[`unit`](/unit "wikilink")<uint32>` location : nrofrows = 5`
`{`
`   `[`attribute`](/attribute "wikilink")<point_rd>` point      := src/location/point;`
`   `[`attribute`](/attribute "wikilink")<string>`   streetname : ['Astreet','CRoad','BStreet','DSquare','BStreet'];`
`   `[`attribute`](/attribute "wikilink")<street>`   street_rel := rlookup(streetname, street/values);`
`} `
[`unit`](/unit "wikilink")<uint32>` road : nrofrows = 4`
`{`
`   `[`attribute`](/attribute "wikilink")<point_rd>` line (arc) := src/road/line;`
`   `[`attribute`](/attribute "wikilink")<string>`   streetname : ['Astreet','BStreet','CRoad','DSquare'];`
`   `[`attribute`](/attribute "wikilink")<street>`   street_rel := rlookup(streetname, street/values);`
`}`
[`unit`](/unit "wikilink")<uint32>` street := unique(roadarcs/street);`

[`unit`](/unit "wikilink")<uint32>` connect_ne := `**`connect_ne`**`(road/line, road/street_rel, location/point, location/street_rel); `

## see also

-   [connect](/connect "wikilink")
-   [connect_eq](/connect_eq "wikilink")
-   [connect_info_ne](/connect_info_ne "wikilink")