---
title: Dijkstra obsolete: dijkstra directed
permalink: /Dijkstra_obsolete:_dijkstra_directed/
---

*[Network functions](/Network_functions "wikilink") obsolete:
dijkstra_directed*

`Starting from GeoDMS version 7.115, a new set of dijkstra functions replace the ones described below. The documentation of this old versions is still available for backward compatibility, the old function will become obsolete in future versions.`

## syntax

-   dijkstra_directed(*impedance*: LinkSet->Measure, *F1*:
    LinkSet->NodeSet, *F2*: LinkSet->NodeSet, *startNodes*:
    startNode->NodeSet)

## definition

The dijkstra_directed function is a variant of the [dijkstra
function](/dijkstra_obsolete:_dijkstra "wikilink"). It is used to apply
the [dijkstra
algorithm](https://en.wikipedia.org/wiki/Dijkstra's_algorithm) in a
[directed graph](https://en.wikipedia.org/wiki/Directed_graph).
[Impedances](/impedance "wikilink") are calculated taken into account
the direction of the links. The *F1* [argument](/argument "wikilink")
defines the start index number for each link, the *F2*
[argument](/argument "wikilink") the end [index
number](/index_numbers "wikilink"). To apply the [dijkstra
algorithm](https://en.wikipedia.org/wiki/Dijkstra's_algorithm) in an
[undirected
graph](https://en.wikipedia.org/wiki/Graph_(discrete_mathematics)#Undirected_graph),
use the [dijkstra function](/dijkstra_obsolete:_dijkstra "wikilink").

See for the signature of the dijkstra_directed function the [dijkstra
function](/dijkstra_obsolete:_dijkstra "wikilink").

## description

Undirected links in a directed graph should be added twice to the
linkset, in both directions.

The [connect](/connect "wikilink") function to add new nodes to the
network is at the moment not supported for directed graphs.

Previous users have partially surpassed this problem by first connecting
to an undirected version of the graph before directing the graph for the
dijkstra_directed function.