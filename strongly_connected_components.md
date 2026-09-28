*[Network functions](Network-functions) > strongly_connected_components*

## syntax

* strongly_connected_components(*from_node_rel*, *to_node_rel*)

## description

The `strongly_connected_components` function identifies [strongly connected components](https://en.wikipedia.org/wiki/Strongly_connected_component) in a directed graph. A strongly connected component (SCC) is a maximal subgraph where every node is reachable from every other node following the direction of the edges.

The function takes two attributes defining the directed edges of the graph:
- *from_node_rel*: for each edge, the source node
- *to_node_rel*: for each edge, the target node

The function uses [Tarjan's algorithm](https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm) to efficiently compute the SCCs in a single pass through the graph.

## applies to

* [attribute](Attribute) *from_node_rel* with domain E (edges) and values unit V (nodes), [UInt32](UInt32) value type
* [attribute](Attribute) *to_node_rel* with domain E (edges) and values unit V (nodes), [UInt32](UInt32) value type

## conditions

1. Both arguments must have the same domain unit (the edge domain E).
2. Both arguments must have the same values unit (the node domain V).
3. Node indices must be valid (within the range of V) or null.
4. **Since GeoDMS 20.22.0** V must have a range that starts at 0, as node values are used as indices; otherwise the operator stops with *the node unit, the values unit of the node relations, must have a range that starts at 0*.

An edge whose *from_node_rel* or *to_node_rel* is null or outside V is ignored. **Since GeoDMS 20.22.0** that holds for the to-node as well, as in [connected_parts](connected_parts); before, an edge with a null or out-of-range *to_node_rel* made the operator write outside its memory, which gave a corrupt result or a crash.

## result

The function returns a new unit P representing the set of strongly connected components, with the following subitems:

| subitem | description |
|---------|-------------|
| **part_rel** | attribute V->P mapping each node to its strongly connected component |
| **PartLink** | unit F representing edges between different SCCs |
| **PartLink/from_rel** | attribute F->P indicating the source SCC of each inter-component edge |
| **PartLink/to_rel** | attribute F->P indicating the target SCC of each inter-component edge |

## performance

| aspect | indication |
|--------|-----------|
| time complexity | O(V + E) where V = number of nodes, E = number of edges |
| memory | O(V + E) for internal data structures |
| parallelization | single-threaded (iterative Tarjan's algorithm) |

This is an efficient linear-time algorithm. For very large graphs (millions of nodes/edges), memory usage scales linearly.

## since version

14.0

## example

```
unit<uint32> Node: nrofrows = 6;
unit<uint32> Edge: nrofrows = 8
{
   attribute<Node> from_node: [0, 1, 2, 3, 3, 4, 5, 5];
   attribute<Node> to_node:   [1, 2, 0, 2, 4, 5, 4, 3];
}

unit<uint32> SCC := strongly_connected_components(Edge/from_node, Edge/to_node);
// Results in 2 SCCs:
// - SCC 0: nodes {0, 1, 2} (cycle)
// - SCC 1: nodes {3, 4, 5} (cycle)
```

## see also

* [connected_parts](connected_parts) - for undirected graph connectivity
* [Network functions](Network-functions)

*GeoDMS ©[Object Vision BV](https://objectvision.nl/). Source code distributed under [GNU GPL-3](https://github.com/ObjectVision/GeoDMS/blob/v14/license.txt). Documentation distributed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.en).*
