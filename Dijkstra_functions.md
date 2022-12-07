---
title: Dijkstra functions
permalink: /Dijkstra_functions/
---

`This page reflects the dijkstra functions of GeoDMS 7.212.`
`See `[`GeoDms`` ``Setups`](/GeoDms_Setups "wikilink")` for installing GeoDMS 7.212 or later.`

*[Network functions](/Network_functions "wikilink") dijkstra functions*

## functions

There are only three preferred dijkstra operations:

-   **dijkstra_s(...)**: when all given startPoints have to be
    considered as a **s**ingle origin zone, resulting in:
    -   an attribute DstZone->Impedance with the lowest route Impedance
        per destination zone.
    -   optional attributes as sub-items depending on the used options.
-   **dijkstra_m(...)** when startPoints can relate to **m**ultiple
    origin zones, resulting in
    -   a **unit<uint32>** reflecting the set of all or all found
        od-pairs
    -   optional attributes as sub-items depending on the used options.
-   **dijkstra_m64(...)**, similar to **dijkstra_m(...)**, but resulting
    in a **unit<uint64>** in order to accommodate more than
    2<sup>32</sup> − 2 od-pairs.

All these operations require at least the following four arguments:

-   options : {∅} → String, a String parameter indicating function
    options, described below.
-   impedance : Link → Impedance, a Measure (Float32 or Float64)
    attribute of Links with the Impedance per Link.
-   f1 : Link → Node, a **Node** attribute of **Link** indicating the
    from node of each link.
-   f2 : Link → Node, a **Node** attribute of **Link** indicating the to
    node of each link.

Note that dijkstra can run different OrgZones in parallel, up to the
number of cores of the running machine, as their tree growing is
independent. This does not affect dijkstra_s, as that only grows one
tree.

## see also

-   [dijkstra general](/dijkstra_general "wikilink")
-   [dijkstra key entities](/dijkstra_key_entities "wikilink")
-   [dijkstra options](/dijkstra_options "wikilink")
-   [dijkstra warning](/dijkstra_warning "wikilink")
-   [dijkstra interaction
    potential](/dijkstra_interaction_potential "wikilink")
-   [dijkstra additional](/dijkstra_additional "wikilink")
-   [dijkstra future](/dijkstra_future "wikilink")
-   [dijkstra links](/dijkstra_links "wikilink")