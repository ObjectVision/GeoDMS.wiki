---
title: Dijkstra example: origin to nearest destination
permalink: /Dijkstra_example:_origin_to_nearest_destination/
---

*[Network functions](/Network_functions "wikilink") dijkstra example:
origin to nearest destination*

## syntax

-   dijkstra_s(*bidirectional;startPoint(Node_rel)*, *Impedance*,
    *Network/F1*, *Network/F2*, *nr_destnode*);

## definition

This example describes how a [dijkstra
functions](/dijkstra_functions "wikilink") can be used to calculate the
[impedance](/impedance "wikilink") per origin to the nearest
destination'''.

The function results in an [attribute](/attribute "wikilink") with the
[values unit](/values_unit "wikilink") of the
*[impedance](/impedance "wikilink")* argument and the [domain
unit](/domain_unit "wikilink") of the nodeset used.

This variant requires four arguments:

1.  *impedance*: a [data item](/data_item "wikilink") with the
    [impedance](/impedance "wikilink") of the links in the linkset;
2.  *F1*: [relation](/relation "wikilink") to the first node of a link
    set;
3.  *F2*: [relation](/relation "wikilink") to the last node of a link
    set;
4.  *nr_destnode*: [relation](/relation "wikilink") to the destination
    node in the destination [domain](/domain_unit "wikilink").

## description

The function results in an [impedance](/impedance "wikilink") for the
nodes in the nodeset. Use the [lookup](/lookup "wikilink") function to
relate these impedances to a set of destinations (see example).

## options

Different options are available for this dijkstra variant. They are
configured with extra options in the first argument, for instance:

1.  **flow calculations**: Use as first
    [argument](/argument "wikilink"):
    'bidirectional;startPoint(Node_rel);node:TraceBack'. The function
    now also results in an [attribute](/attribute "wikilink") named:
    traceback, indicating for each node which link brings it back one
    step further back towards the nearest start node, used to calculate
    flows.
2.  **directed graph**: The option bidirectional in the first
    [argument](/argument "wikilink") is used to apply the [dijkstra
    algorithm](https://en.wikipedia.org/wiki/Dijkstra's_algorithm) in an
    [undirected
    graph](https://en.wikipedia.org/wiki/Graph_(discrete_mathematics)#Undirected_graph).
    All links can be traversed in both directions. Use as first
    argument: 'directed;startPoint(Node_rel); for [directed
    graphs](https://en.wikipedia.org/wiki/Directed_graph).
3.  **maximum impedance**: A maximum [impedance](/impedance "wikilink")
    can be configured if distances above a treshold are not relevant for
    instance to increae the calculation speed. To configure a maximum
    impance, configure as first argument:
    'bidirectional;startPoint(Node_rel);cut(OrgZone_max_imp)' and as
    fifth argument a parameter with the values unit of the impedance
    argument and the cut value. All resulting values for the nodeset
    above the maximum impedance will get the maxiximum value for the
    value type of the impedance argument.

## applies to

-   [data item](/data_item "wikilink") *impedance* with float32 or
    float64 [value type](/value_type "wikilink")
-   [data items](/data_item "wikilink") *F1*, *F2* and *nr_destnode*
    with unit32 [value type](/value_type "wikilink")

## conditions

The [domain](/domain_unit "wikilink") of
[attributes](/attribute "wikilink") *impedance*, *F1* and *F2* must
match.

## since version

7.115

## example

[`attribute`](/attribute "wikilink")<meter>` dist_nodeset (nodeset):= `**`dijkstra_s`**`(`
`       'bidirectional;startPoint(node_rel)'`
`      , LinkSet/length`
`      , Network/F1`
`      , Network/F2`
`      , destnoder_rel`
`   );`

[`attribute`](/attribute "wikilink")<meter>` distance (origin) := dist_nodeset[network/OrgNode_rel];`

|         |     |     |
|---------|-----|-----|
| length  | F1  | F2  |
| 92.66   | 8   | 7   |
| 88.72   | 1   | 4   |
| 190.76  | 16  | 15  |
| 79.42   | 2   | 3   |
| 131.01  | 5   | 4   |
| 63.08   | 6   | 7   |
| 56.50   | 9   | 10  |
| 119.52  | 12  | 11  |
| 220.47  | 14  | 15  |
| 180.79  | 18  | 20  |
| 610.39  | 19  | 17  |
| 18.67   | 3   | 0   |
| 782.38  | 4   | 11  |
| 909.26  | 7   | 1   |
| 688.6   | 10  | 3   |
| 26.78   | 11  | 13  |
| 2161.49 | 13  | 17  |
| 2048.6  | 15  | 10  |
| 41.71   | 20  | 21  |
| 137.24  | 17  | 20  |

*domain linkset, nr of rows = 19*


|               |
|---------------|
| destnoder_rel |
| 14            |
| 6             |
| 2             |
| 9             |

*domain Destination, nr of rows = 4*


|                  |
|------------------|
| **dist_nodeset** |
| **98.09**        |
| **972.34**       |
| **0**            |
| **79.43**        |
| **1061.05**      |
| **1192.06**      |
| **0**            |
| **63.08**        |
| **155.74**       |
| **824.54**       |
| **768.03**       |
| **1843.44**      |
| **1962.96**      |
| **1870.21**      |
| **0**            |
| **220.47**       |
| **411.23**       |
| **610.39**       |
| **928.43**       |
| **0**            |
| **747.63**       |
| **789.34**       |

*domain nodeset, nr of rows = 21*


|              |
|--------------|
| **distance** |
| **0**        |
| **1962.96**  |
| **824.54**   |
| **928.43**   |
| **1192.06**  |

*domain origin, nr of rows = 5*