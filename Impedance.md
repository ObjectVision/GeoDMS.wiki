---
title: Impedance
permalink: /Impedance/
---

## definition

The impedance is a resistance measure for travelling a network and/or
it's parts. The impedance can e.g. indicate:

-   the distance of the link(s) (the
    [arc_length](/arc_length "wikilink") function can be used to
    calculate the length af an arc);
-   the travel time;
-   the travel costs.

In Dutch the word reisweerstand is used for impedance.

## GeoDMS implementation

The impendance is implemented as a [data item](/data_item "wikilink")
with a set of links as [domain unit](/domain_unit "wikilink") and a
(additive, non-negative) resistance measure as its [values
unit](/values_unit "wikilink"), like meter or second.

## functions

Impedances are [arguments](/argument "wikilink") of the [dijkstra
functions](/dijkstra_functions "wikilink").