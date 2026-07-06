*[[Geometric functions]] point_yx function*

![](images/point_function.png)

## syntax

-  point_yx(*Y coordinate*, *X coordinate*, *optional coordinate unit*)

## definition

point_yx(*Y coordinate*, *X coordinate*, *optional coordinate unit*) results in a two-dimensional **[[point]] [[data item]]**.

## conditions

1. The value type of the *Y coordinate* and *X coordinate* data items must match with each other and with the *coordinate unit*:
   - uint16 data items for wpoint [[units|unit]];
   - int16 data items for spoint units;
   - uint32 data items for upoint units;
   - int32 data items for ipoint units;
   - float32 data items for fpoint units;
   - float64 data items for dpoint units.
2. The [[domain units|domain unit]] of the *Y coordinate*, *X coordinate* and resulting data items must match.

## since version

14.9.0

## example

```
attribute<fpoint> pointYX (ADomain) := point_yx(Ycoord, Xcoord, fpoint);
```

| Ycoord | Xcoord | **pointYX** 1)       |
|-------:|-------:|----------------------|
| 401331 | 115135 | **{401331, 115135}** |
| 399476 | 111803 | **{399476, 111803}** |
| 399289 | 114903 | **{399289, 114903}** |
| 401729 | 111353 | **{401729, 111353}** |
| 398696 | 111741 | **{398696, 111741}** |

*ADomain, nr of rows = 5*

_1) default visualisation order of point data items in the table view is YX._

## see also
* [[point_xy]]

