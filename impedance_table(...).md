*[Network functions](Network-functions) > [Impedance functions](Impedance-functions) > impedance_table*

Use impedance_table if you need a table with the impedance to the nearest destination from each origin.

Example:

```
attribute<float32> DistanceToNearestDest (NodeSet) := 
	impedance_table('bidirectional;startPoint(Node_rel)'
		, Network/Impedance
		, Network/F1
		, Network/F2
		///
		, NodeSet/OrgNode_rel
	);

```

Other options can be added to this basic setup, such as [limit or cut](https://github.com/ObjectVision/GeoDMS/wiki/Impedance-options#filters).