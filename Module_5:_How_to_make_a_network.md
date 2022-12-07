---
title: Module 5: How to make a network
permalink: /Module_5:_How_to_make_a_network/
---

In this section we will do a deep dive in how to create a connected work
and all the consequential items we need to create before using Dijkstra
algoritms.

We start where we left of in the previous page: [Module 5: Working with
networks](/Module_5:_Working_with_networks "wikilink").

### template instantiation to create the network

In the configuration file you'll find the
[container](/container "wikilink") *NetwerkSpec*, in here the actual
network is created, amended and thus prepared for the analysis.

[`container`](/container "wikilink")` NetworkSpec :=`
`  `[`templates`](/template "wikilink")`/MakeNetwork(`
`      org`
`    , dest`
`    , SourceData/Car_network`
`    , org/WeightedAddressCentroid`
`    , dest/geometry`
`    , SourceData/Car_network/line`
`    , 'car'`
` );`

This is called a [template](/template "wikilink") instantiation. A
[container](/container "wikilink") is configured which calls the
[template](/template "wikilink") *MakeNetwork*, and passes along a set
of case [parameters](/parameter "wikilink"). This particular
[template](/template "wikilink") needs 7 case
[parameters](/parameter "wikilink"), what case
[parameters](/parameter "wikilink") are needed is configured in the
[template](/template "wikilink") itself:

[`template`](/template "wikilink")` MakeNetwork`
`{`
`   // begin case `[`parameters`](/parameter "wikilink")
`   `[`unit`](/unit "wikilink")<uint32>` orgDomain;`
`   `[`unit`](/unit "wikilink")<uint32>` destDomain;`
`   `[`unit`](/unit "wikilink")<uint32>` roadDomain;`

`   `[`attribute`](/attribute "wikilink")<rdc>` orgLocations  (orgDomain);`
`   `[`attribute`](/attribute "wikilink")<rdc>` destLocations (destDomain);`
`   `[`attribute`](/attribute "wikilink")<rdc>` roads         (arc, roadDomain);`

`   `[`parameter`](/parameter "wikilink")<string>` network_type;`
`   // end case `[`parameters`](/parameter "wikilink")

`   ...`
`}`

So this [template](/template "wikilink") interprets the first 7
arguments as these
[units](/unit "wikilink")/[attributes](/attribute "wikilink")/[parameters](/parameter "wikilink").
Within this [template](/template "wikilink") you can refer to these case
[parameters](/parameter "wikilink") as you would refer to any other
item.

### select a fully connected network

The next [container](/container "wikilink") in the
[template](/template "wikilink") is called *MakeConnectedRoads*, this
piece of script makes sure that only roads that are actually connected
to the main netwerk are considered. Since we cannot travel to and from a
road that has no connection to the main network. First we make two
[attributes](/attribute "wikilink") which contain the start and
endpoints of each arc in the road network, using the [first
_node](/first_node "wikilink") and [last_node](/last_node "wikilink")
operators

[`attribute`](/attribute "wikilink")<rdc>` first_point (roadDomain) := first_node(roads);`
[`attribute`](/attribute "wikilink")<rdc>` last_point  (roadDomain) := last_node(roads);`

Using the operator
[union_[unit](unit "wikilink")](/union_[[unit "wikilink"), the domain
[unit](/unit "wikilink") roadDomain is duplicated and appended. In
combination with the [attribute](/attribute "wikilink") operator
[union_data](/union_data "wikilink") the pointset first_point and
last_point from the roadDomain are combined into a single pointset. To
assign the SequenceNr, or relation to the original arcs, to each point,
you will take the id number ([id](/id "wikilink")) modulo the number of
rows ([nrofrows](/nrofrows "wikilink")) from the roadDomain. To tell
GeoDMS that this is an index number to another domain, set the value
type to that domain (roadDomain) and cast the expression to that value
type using the [value](/value "wikilink") operator. By right-clicking on
the item in the GeoDMS GUI or pressing CTRL + D while selecting this
item, you can view the data in a table form.

[`attribute`](/attribute "wikilink")<roadDomain>` SequenceNr := value(id(.) % nrofrows(roadDomain), roadDomain);`

The next important step is to find unique nodes in the network. A node
in this case is each begin or endpoint of a link. We find the unique
nodes by using the [unique](/unique "wikilink") operator of the point
geometries. This results in a new domain, which consequently has a
smaller or equal number of records than the original domain (in this
case the Pointset).

Then, you'll find the F1 and F2, which are the relation
[attributes](/attribute "wikilink") to the from points (start node) and
to points (end node) of the links. We find this relation by looking up
the first_point geometry in the NodeSet (which was the set of unique
points), using the [rlookup](/rlookup "wikilink") operator. Remember,
since this is again a relation [attribute](/attribute "wikilink"), we
must set the value type to the target domain.

[`attribute`](/attribute "wikilink")<NodeSet>` F1 (roadDomain) := rlookup(first_point, NodeSet/Values);`
[`attribute`](/attribute "wikilink")<NodeSet>` F2 (roadDomain) := rlookup(last_point,  NodeSet/Values);`

We then use those in combination with the
[connected_parts](/connected_parts "wikilink") operator to see to which
connected network a link is connected. That operator creates an
[attribute](/attribute "wikilink") called PartNr that relates to the
network (or part) to which a link is connected. You could assume that
the network with the most nodes in it is the main network, so in order
to determine this, we count the number of nodes in each part. This can
be accomplished by giving each record the value 1
([const](/const "wikilink")) and then summing ([sum](/sum "wikilink"))
each record over the PartNr:

[`attribute`](/attribute "wikilink")<uint32>` NrOfNodes := sum(const(1, NodeSet), PartNr);`

Then by determining the maximum value ([max](/max "wikilink")) we can
lookup which PartNr (or sub-network) has the most nodes and therefore
should be considered the main network.

[`parameter`](/parameter "wikilink")<uint32>` MaxNrOfNodes := max(NrOfNodes);`
[`parameter`](/parameter "wikilink")`<.>      Main         := rlookup(MaxNrOfNodes, NrOfNodes);`

We then create a [subset](/subset "wikilink") of the nodes which are not
connected to that main network. When creating a subset based on a
certain condition, we can lookup and add
[attributes](/attribute "wikilink") using that selection with the
nr_OrgEntity. That is the index number of the records that are in the
selection.

[`unit`](/unit "wikilink")<uint32>` NodesNotConnected := Subset(networks/partnr <> networks/main)`
`{`
`   `[`attribute`](/attribute "wikilink")<rdc>` Point := NodeSet/Values[Nr_OrgEntity];`
`}`

Now, we need to make an [attribute](/attribute "wikilink") in the
roadDomain that identifies which arcs are part of the connected network,
so that we can create subset based on that. This is a compound
expression, first we do a [rlookup](/rlookup "wikilink") that gives the
index number of each point in Pointset domain from the NodesNotConnected
domain. Since these are nodes that are *not* connected, we create a
boolean of those points that are not in the NodesNotConnected domain.
And finally, we want the arc not the points. So we use the inverted
relation of the SequenceNr to find those arcs.

[`attribute`](/attribute "wikilink")<bool>` IsConnected (roadDomain) := isNull(rlookup(Pointset/point, NodesNotConnected/point))[invert(Pointset/SequenceNr)];`

As mentioned earlier, we now only need to take a subset to get all the
connected roads:

[`unit`](/unit "wikilink")<uint32>` Result := Subset(IsConnected)`
`{`
`   `[`attribute`](/attribute "wikilink")<rdc>`          line (arc) := roads[nr_OrgEntity];`
`   `[`attribute`](/attribute "wikilink")<OSM/roadtype>` roadtype   := roadDomain/roadtype[nr_OrgEntity];`
`}`

### connect origin and destinations to network

In the previous section we have selected a fully connected network. Now
we will connect our origin and destination points to that network.
Points could seemingly lie on a road, but might not exactly do so, or
points could be far away from a road. In either case, we need to connect
them (for an illustration (in Dutch) look
[here](/Hoe_worden_afstanden_berekend_over_een_wegennetwerk "wikilink")).
Therefore we first combine all points into a single
[unit](/unit "wikilink") using [Union unit](/Union_unit "wikilink") and
[union_data](/union_data "wikilink") as you have seen before. Since
there could be duplicates, we identify and omit those using the
[unique](/unique "wikilink") operator:

[`unit`](/unit "wikilink")<uint32>` Locations := union_`[`unit`](/unit "wikilink")`(orgDomain, destDomain)`
`{`
`   `[`attribute`](/attribute "wikilink")<rdc>` Valuese := union_data(., orgLocations, destLocations) `
`}`

[`unit`](/unit "wikilink")<uint32>` UniqueLocation := unique(Locations/values);`

And finally we use the [connect](/connect "wikilink") operator to
connect the points to the road network. Obviously, these new connection
do not have an assigned roadtype. We therefore manually assign a
roadtype called 'connecting link' to those, the index number of that
road type is 69.

[`unit`](/unit "wikilink")<uint32>` RoadsWithLocations := connect(MakeConnectedRoads/result/line, OrgToDest/UniqueLocation/values)`
`{`
`    `[`attribute`](/attribute "wikilink")<OSM/roadtype>`  roadtype := MakeDefined(MakeConnectedRoads/result/roadtype[nr_OrgEntity], value(69,OSM/roadtype));`
`}`

### create a linkset and calculate impedances

Now we have a fully connected network, to which our origin and
destination points are connected, but we do not have a complete set of
impedances. Impedance is the resistance of a segment of road. It is
displayed as the time needed to travel over that segment. It, therefore,
depends on type of transport used. In this example, we are using the
car. In the OSM classifications the maximum speed per road type is
pre-configured. Since we know the road type for each segment we can look
this up. But first, we will need to split the arc set to segments using
[arc2segm](/arc2segm "wikilink"), we then have individual straight
segments. We calculate then the impedance per segment by first measuring
the length of that segment using [arc_length](/arc_length "wikilink")
and dividing that by the looked up speed from the classifications.

[`unit`](/unit "wikilink")` `<uint32>` LinkSet := arc2segm(RoadsWithLocations/UnionData)`
`,   DialogData = "segments"`
`,   DialogType = "Map"`
`{`
`   `[`attribute`](/attribute "wikilink")<rdc>`          segments (arc) := points2sequence(PointSet/Point, PointSet/SequenceNr, PointSet/Ordinal);`
`   `[`attribute`](/attribute "wikilink")<OSM/roadtype>` roadtype       := RoadsWithLocations/roadtype[SequenceNr];`
`   `[`attribute`](/attribute "wikilink")<second>`       impedance_link := arc_length(segments, m) / OSM/roadtype/CarSpeedOutside_ms[roadtype];`
` `
`   `[`unit`](/unit "wikilink")<uint32>` PointSet := Union_`[`unit`](/unit "wikilink")`(LinkSet, LinkSet)`
`   {`
`      `[`attribute`](/attribute "wikilink")<rdc>`     Point      := Union_Data(., LinkSet/point, LinkSet/nextpoint);`
`      `[`attribute`](/attribute "wikilink")<LinkSet>` SequenceNr := value(id(.) % nrofrows(LinkSet), LinkSet);`
`      `[`attribute`](/attribute "wikilink")<uint32>`  Ordinal    := id(.) / nrofrows(LinkSet);`
`   }`
`}`

The Dijkstra algorithm we will use to do the actual network analysis
needs several [attributes](/attribute "wikilink") to run. First, it
needs a [unit](/unit "wikilink") that contains all the nodes in the
network, the NodeSet. In order to create this, we will. like we have
done before, create a point set with all points using
[union_[unit](unit "wikilink")](/union_[[unit "wikilink") and
[union_data](/union_data "wikilink"). The second and third item are the
F1 and F2, which are the starting and end point of each link (segment).
The fourth item we need is the previously created impedance, here we
only link to that item. The fifth and sixth items are the index numbers
of origin and destination nodes in the NodeSet.

[`unit`](/unit "wikilink")<uint32>` NodeSet  := unique(LinkSet/PointSet/Point);`

[`attribute`](/attribute "wikilink")<NodeSet>` F1 (LinkSet) := rlookup(LinkSet/Point,     NodeSet/Values);`
[`attribute`](/attribute "wikilink")<NodeSet>` F2 (LinkSet) := rlookup(LinkSet/nextpoint, NodeSet/Values);`

[`attribute`](/attribute "wikilink")<second>`  impedance   (LinkSet)    := LinkSet/impedance_link; `
[`attribute`](/attribute "wikilink")<NodeSet>` nr_orgNode  (orgDomain)  := rlookup(orgLocations, NodeSet/Values);`
[`attribute`](/attribute "wikilink")<NodeSet>` nr_destNode (destDomain) := rlookup(destLocations, NodeSet/Values);`

</pre>

Now the network is ready to be used, click here to return to the main
page of [Module 5: Working with
networks](/Module_5:_Working_with_networks "wikilink").