---
title: Dijkstra future
permalink: /Dijkstra_future/
---

*[Network functions](/Network_functions "wikilink") dijkstra future*

## possible extensions

1.  Log-logistic distance decay **d -> 1/(1+e<sup>a+blnd</sup>) = 1 /
    (1+e<sup>a</sup>d<sup>b</sup>)**.

## possible speedup optimizations

1.  Parallel processing of different OrgZones, as most time is now spent
    in growing trees, which can be done per origin zone separately, a
    speedup factor is expected close to the number of available cores
2.  Pre processing, overview:
    <http://algo2.iti.kit.edu/schultes/hwy/dynamic.pdf> using:
    -   **highway hierarchies** along the lines of
        <http://algo2.iti.kit.edu/schultes/hwy/distTable.pdf>, and
        <http://algo2.iti.kit.edu/schultes/hwy/esaHwyHierarchiesSlides.pdf>
    -   **edge reduction**
    -   **transit node routing** and separators
    -   **A\* methods**, geometric containment and goal direction
        search, useful only for individual OD-pairs.

## see also

-   [dijkstra general](/dijkstra_general "wikilink")
-   [dijkstra key entities](/dijkstra_key_entities "wikilink")
-   [dijkstra functions](/dijkstra_functions "wikilink")
-   [dijkstra options](/dijkstra_options "wikilink")
-   [dijkstra warning](/dijkstra_warning "wikilink")
-   [dijkstra interaction
    potential](/dijkstra_interaction_potential "wikilink")
-   [dijkstra additional](/dijkstra_additional "wikilink")
-   [dijkstra links](/dijkstra_links "wikilink")