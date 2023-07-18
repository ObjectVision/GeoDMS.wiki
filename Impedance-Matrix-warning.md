*[[Network functions]] dijkstra warning*

## memory and disk issues

The od variants of the dijkstra functions result in a [[domain unit]] which is a subset of the cartesian product of the origin and destination domain units.

Be aware that this could result in a very large array, causing memory and disk issues. Be aware of the [[cardinality]] of these resulting domain units, especially when a full od table is requested.

For full symmetric od matrices, keep number or elements of the origin/destination domain units limited (we have experience with domain of 10.000 elements or less), use filters to cut the route search, or a consider asymmetric variant with a lower number of origin zones.

## see also

- [[dijkstra general]]
- [[dijkstra key entities]]
- [[dijkstra functions]]
- [[dijkstra options]]
- [[dijkstra interaction potential]]
- [[dijkstra additional]]
- [[dijkstra future]]
- [[dijkstra links]]