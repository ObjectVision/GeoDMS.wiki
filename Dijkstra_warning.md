---
title: Dijkstra warning
permalink: /Dijkstra_warning/
---

*[Network functions](/Network_functions "wikilink") dijkstra warning*

## memory and disk issues

The od variants of the dijkstra functions result in a
[domain](/domain_unit "wikilink") which is a subset of the cartesian
product of the origin and destination
[domains](/domain_unit "wikilink").

Be aware that this could result in a very large array, causing memory
and disk issues. Be aware of the [cardinality](/cardinality "wikilink")
of these resulting [domains](/domain_unit "wikilink"), especially when a
full od table is requested.

For full symmetric od matrices, keep the origin/destination
[domains](/domain_unit "wikilink") limited (we have experience with
domain of 10.000 elements or less), use filters to cut the route search,
or a consider asymmetric variant with a lower number of origin zones.

## see also

-   [dijkstra general](/dijkstra_general "wikilink")
-   [dijkstra key entities](/dijkstra_key_entities "wikilink")
-   [dijkstra functions](/dijkstra_functions "wikilink")
-   [dijkstra options](/dijkstra_options "wikilink")
-   [dijkstra interaction
    potential](/dijkstra_interaction_potential "wikilink")
-   [dijkstra additional](/dijkstra_additional "wikilink")
-   [dijkstra future](/dijkstra_future "wikilink")
-   [dijkstra links](/dijkstra_links "wikilink")