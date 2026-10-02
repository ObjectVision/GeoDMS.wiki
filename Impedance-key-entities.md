Key entities of the [[arguments|argument]] and results of the Impedance functions are:

Node: a set of abstract locations, connected by links. In [graph theory](https://en.wikipedia.org/wiki/Graph_theory) a node is often called a [vertex](https://en.wikipedia.org/wiki/Vertex_(graph_theory)).

Link: a set of connections between nodes identified by two mappings, *f*<sub>1</sub> : Link → Node, and *f*<sub>2</sub> : Link → Node indicating the start and end node for each link. In [graph theory](https://en.wikipedia.org/wiki/Graph_theory) a link is often called an [edge](https://en.wikipedia.org/wiki/Glossary_of_graph_theory_terms#edge).

OrgZone: a set of origins

DstZone: a set of destinations

startPoint: a set of combinations of origins and nodes (thus allowing multiple nodes per origin and multiple origins per node).

endPoint: a set of combinations of destinations and nodes (thus allowing multiple nodes per destination and multiple destinations per node).

Depending on the given arguments, it may well be that these entities are not distinctive, for example, OrgZone may be equal to DstZone.

**Since GeoDMS 20.22.0** Node, OrgZone and DstZone must have a range that starts at 0, as their values are used as indices; the impedance functions stop with *the node unit must have a range that starts at 0* (or origin zone unit, destination zone unit). Before, on a unit of imported ids such as range(uint32, 1, N+1), a node or zone id of N passed the range check and was used one past the end of the arrays.

Relevant [[values units|values unit]] are:

Impedance: a non-negative numerical expression of travel resistance for which comparison and addition make sense.

Impedance2: a non-negative numerical expression of an alternative travel resistance for which addition makes sense. If no alternative impedance is given, Impedance2 is set equal to Impedance.

Mass: a non-negative numerical expression of OrgZone-related demand or DstZone-related supply

## see also

- [[Impedance general]]
- [[Impedance functions]]
- [[Impedance options]]
- [[Impedance warning]]
- [[Impedance interaction potential]]
- [[Impedance additional]]
- [[Impedance future]]
- [[Impedance links]]
- [[Impedance examples|Dijkstra-examples]]