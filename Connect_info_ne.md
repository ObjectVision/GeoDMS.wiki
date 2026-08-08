*[[Network functions]] connect_info_ne*

## syntax

- connect_info_ne(*arc_polygon_dataitem*, *arc_polygon_match_dataitem*, *point_dataitem*, *point_match_dataitem*)
- connect_info_ne(*arc_polygon_dataitem*, *arc_polygon_match_dataitem*, *point_dataitem*, *point_match_dataitem*, *maxSqrDist*)

The match data items (argument 2 and 4) must have [[value type|value types]] **uint32**; only points whose match value differs from the arc's match value are connected. Other value types (e.g. string) are not accepted (as of GeoDMS 20.8.0 only the uint32 instantiation is registered, see geo/dll/src/Connect.cpp).

## definition

The connect_info_ne works in a similar way and results in the same [[attributes|attribute]] as the [[connect_info]] function, only based on 
connections with the [[connect_ne]] instead of the [[connect]] function.

The connect_info_ne has the same arguments as the [[connect_ne]] function.

## see also

- [[connect_ne]]
- [[connect_info]]
- [[connect_info_eq]]