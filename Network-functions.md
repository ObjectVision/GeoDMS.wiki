Network [[functions|Operators and functions]] are used to build and calculate with [network topologies](https://en.wikipedia.org/wiki/Network_topology) like [[connect]] or [[impedance|Impedance-functions]]

These pages document what each function does and how to call it. For the methods they implement, such as how to choose an accessibility indicator, which network data to start from and how to connect origins and destinations to a network, see the [Accessibility Modelling wiki](https://github.com/ObjectVision/AccessibilityModelling/wiki). How the connect, matrix and impedance functions relate to each other, and to a JOIN in SQL, is the subject of [[Spatial joins and allocation]].

- [[first_node]] - *a point data item with the coordinates of the first point of an arc or polygon*
- [[last_node]]  - *a point data item with the coordinates of the last point of an arc or polygon*

<!-- -->

- [[connect]] - *creates the nearest point on an arc/polygon data item from a point data item or finds the nearest point in a point data item from another point data item. Includes an optional maximum geographic search radius*
- [[connect_eq]] - *creates the nearest point on an arc/polygon data item from a point data item if the values of two data items match*
- [[connect_ne]] - *creates the nearest point on an arc/polygon data item from a point data item if the values of two data items do not match*
- [[connect_neighbour]] - *a relation to the nearest point in the same point data item, not being the point itself*
- [[connect_info]] - *information for each point on the connection to an arc/polygon data item, as made by the connect function*
- [[connect_info_eq]] - *information for each point on the connection to an arc/polygon data item, as made by the connect_eq function*
- [[connect_info_ne]] - *information for each point on the connection to an arc/polygon data item, as made by the connect_ne function*
- dist_info_eq - *as [[dist_info]], but points only connect to arcs with an EQUAL (uint32) match value*
- dist_info_ne - *as [[dist_info]], but points only connect to arcs with an UNequal (uint32) match value*
- [[dist_info]] - *variant of [[connect_info]] to only show the distance between arc/polygon data item and points*
- [[connect_matrix]] - *ALL points within a maximum distance per feature, as a sparse matrix of pairs, instead of only the nearest one*
- connect_matrix_eq / connect_matrix_ne - *as [[connect_matrix]], but only pairs whose (uint32) match values are equal resp. unequal*
- [[dist_matrix]] - *variant of [[connect_matrix]] that reports only the distance of each pair*
- dist_matrix_eq / dist_matrix_ne - *as [[dist_matrix]], with the same match condition as connect_matrix_eq / _ne*
- [[connected_parts]] - *the connected (sub)networks that exist in a set of links*
- [[strongly_connected_components]] - *identifies strongly connected components in a directed graph*
- [[capacitated_connect]] - *finds the nearest point in a point data item from another point data item with a capacity constraint*

<!-- -->

- [[Impedance general]] - *a description of the dijkstra algorithm*
- [[Impedance key entities]] - *a description on nodes and links*
- [[Impedance functions]] - *how to apply the impedance function*
- [[Impedance options]] - *optional parameters of the impedance function*
- [[Impedance warning]] - *warning if the impedance is applied with very large datasets*
- [[Impedance interaction potential]] - *additional information on the concept of interaction potential*
- [[Impedance additional]] - *some additional information on impedance functions*
- [[Impedance future]] - *our ideas on potential future impedance functionality*
- [[Impedance links]] - *interesting links*
- [[Impedance example origin to nearest destination]] - *an example of how to apply the impedance function to calculate the distances of a point set to the nearest point in another point set*

<!-- -->

- [[Impedance obsolete dijkstra]]
- [[Impedance obsolete dijkstra OD]]
- [[Impedance obsolete dijkstra directed]]

<!-- -->

- [[trace_back]] - *the amount of flow for each link in the network.*
- [[service_area]] - *the relation to the nearest destination node for each node in the node set.*

- spatialIndex - *quadtree cell id per (lowerbound, upperbound) range; the level argument type selects the result type (uint4 level -> uint32 id, uint2 -> uint8, bool -> uint4)*
  - **Since GeoDMS 20.23.1** the root box of the quadtree spans the bounds of the whole domain, so the ids of a tiled domain are cells of one quadtree; before, each tile had a root box of its own and the ids of two tiles could not be compared. Bounds given as parameters with the level as an attribute give every element an id, where only the first one was written, and a null bound gives null (0 for the uint4 ids of a bool level). Ids calculated with an older version on a tiled domain have to be recalculated.