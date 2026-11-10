*[[Network functions]] connect_info_eq*

## syntax

- connect_info_eq(*arc_polygon_dataitem*, *arc_polygon_match_dataitem*, *point_dataitem*, *point_match_dataitem*)
- connect_info_eq(*arc_polygon_dataitem*, *arc_polygon_match_dataitem*, *point_dataitem*, *point_match_dataitem*, *maxSqrDist*)
- connect_info_eq(*point_dataitem*, *point_match_dataitem*, *arc_polygon_dataitem*, *arc_polygon_match_dataitem*[, *maxSqrDist*])

The match data items (argument 2 and 4) must have [[value type|value types]] uint32; only points whose match value equals the arc's match value are connected. Other value types (e.g. string) are not accepted, as only the uint32 instantiation is registered (see geo/dll/src/Connect.cpp).

## definition

The connect_info_eq works in a similar way and results in the same [[attributes|attribute]] as the [[connect_info]] function, only based on
connections with the [[connect_eq]] instead of the [[connect]] function.

The connect_info_eq has the same arguments as the [[connect_eq]] function.

The geometry arguments may also be given in the other order, the points first, each geometry with its own match data item, so that every arc reports the nearest qualifying point instead. The relation member is then named point_rel rather than arc_rel, and it is the arc whose null match value waives the comparison. See [[connect_info]].

## since version

The form with the points first since 20.19.2.

## see also

- [[connect_eq]]
- [[connect_info]]
- [[connect_info_ne]]