---
title: Dijkstra key entities
permalink: /Dijkstra_key_entities/
---

`This page reflects the dijkstra functions of GeoDMS 7.212.`
`See `[`GeoDms`` ``Setups`](/GeoDms_Setups "wikilink")` for installing GeoDMS 7.212 or later.`

*[Network functions](/Network_functions "wikilink") dijkstra key
entities*

## entities

Key entities of the [arguments](/argument "wikilink") and results of
these functions are:

Node: a set of abstract locations, connected by links. In [graph theory](https://en.wikipedia.org/wiki/Graph_theory) a node is often called a [vertex](https://en.wikipedia.org/wiki/Vertex_(graph_theory)).
Link: a set of connections between nodes identified by two mappings, *f*<sub>1</sub> : Link → Node, and *f*<sub>2</sub> : Link → Node indicating the start and end node for each link.In [graph theory](https://en.wikipedia.org/wiki/Graph_theory) a link is often called an [edge](https://en.wikipedia.org/wiki/Glossary_of_graph_theory_terms#edge)
OrgZone: a set of origins
DstZone: a set of destinations
startPoint: a set of combinations of origins and nodes (thus allowing multiple nodes per origin and multiple origins per node).
endPoint: a set of combinations of destinations and nodes (thus allowing multiple nodes per destination and multiple destinations per node).

Depending on the given [arguments](/argument "wikilink"), it may well be
that these entities are not distinctive, for example: OrgZone may be
equal to DstZone.

Relevant [values units](/values_unit "wikilink") are:

Impedance: a non-negative numerical expression of travel resistance for which comparison and addition make sense.
Impedance2: a non-negative numerical expression of an alternative travel resistance for which addition make sense. If no alternative impedance is given, Impedance2 is set equal to Impedance.
Mass: a non-negative numerical expression of OrgZone related demand or DstZone related supply

## see also

-   [dijkstra general](/dijkstra_general "wikilink")
-   [dijkstra functions](/dijkstra_functions "wikilink")
-   [dijkstra options](/dijkstra_options "wikilink")
-   [dijkstra warning](/dijkstra_warning "wikilink")
-   [dijkstra interaction
    potential](/dijkstra_interaction_potential "wikilink")
-   [dijkstra additional](/dijkstra_additional "wikilink")
-   [dijkstra future](/dijkstra_future "wikilink")
-   [dijkstra links](/dijkstra_links "wikilink")