*[[Constant functions]] null*

The keyword Null is used in the GeoDMS to indicate [missing data](https://en.wikipedia.org/wiki/Missing_data).

The constant: null_suffix can be used in expressions, it is important to use the version with the correct [[value type]], see the following table:

| <sup>Value type</sup> | <sup>Name</sup> |
| :--                       | :--                 |
| <sup>[[uint8]]</sup>      | <sup>null_b</sup>   |
| <sup>[[uint16]]</sup>     | <sup>null_w</sup>   |
|<sup>[[uint32]]</sup>      | <sup>null_u</sup>   |
|<sup>[[uint64]]</sup>      | <sup>null_u64</sup> |
|<sup>[[int8]]</sup>        | <sup>null_c</sup>   |
|<sup>[[int16]]</sup>       | <sup>null_s</sup>   |
|<sup>[[int32]]</sup>       | <sup>null_i</sup>   |
|<sup>[[int64]]</sup>       | <sup>null_i64</sup> |
|<sup>[[float32]]</sup>     | <sup>null_f</sup>   |
|<sup>[[float64]]</sup>     | <sup>null_d</sup>   |
|<sup>[[spoint]]</sup>      | <sup>null_sp</sup>  |
|<sup>[[wpoint]]</sup>      | <sup>null_wp</sup>  |
|<sup>[[ipoint]]</sup>      | <sup>null_ip</sup>  | 
|<sup>[[upoint]]</sup>      | <sup>null_up</sup>  |
|<sup>[[fpoint]]</sup>      | <sup>null_fp</sup>  |
|<sup>[[dpoint]]</sup>      | <sup>null_dp</sup>  |

## syntax

- null_suffix

## definition

null_suffix results in the null data value for the [[value type]] defined by the suffix.

## applies to

[[data item]] with the value type defined by the suffix.  

## since

version 14.3.0

## example

```
parameter<float32> param_null_f := null_f;
```

result: param_null_f = null

## Internal sentinel encoding (and a worked debugging example)

Each value type encodes "null" with a fixed bit pattern. Knowing the exact pattern matters when diagnosing "I expected NULL but got a defined-looking value" bugs, because a sentinel from one type reinterpreted as another can produce surprising defined values.

| <sup>Value type</sup> | <sup>NULL sentinel (bits)</sup> | <sup>If reinterpreted as same-width signed Int</sup> |
| :-- | :-- | :-- |
| <sup>UInt8</sup>   | <sup>0xFF</sup>       | <sup>−1</sup> |
| <sup>UInt16</sup>  | <sup>0xFFFF</sup>     | <sup>−1</sup> |
| <sup>UInt32</sup>  | <sup>0xFFFFFFFF</sup> | <sup>**−1**</sup> |
| <sup>UInt64</sup>  | <sup>0xFFFF…FFFF</sup>| <sup>−1</sup> |
| <sup>Int8</sup>    | <sup>0x80 = INT8_MIN</sup>   | <sup>−128</sup> |
| <sup>Int16</sup>   | <sup>0x8000 = INT16_MIN</sup>| <sup>−32 768</sup> |
| <sup>Int32</sup>   | <sup>0x80000000 = INT32_MIN</sup>| <sup>−2 147 483 648</sup> |
| <sup>Float32 / Float64</sup> | <sup>NaN</sup> | <sup>n/a</sup> |
| <sup>2D points (spoint, ipoint, fpoint, dpoint, …)</sup> | <sup>both components = the type's NULL sentinel</sup> | <sup>see signed/unsigned components above</sup> |

Note that the NULL pattern for **unsigned** integer types is `−1` (all-ones), while for **signed** integer types it is `INT_MIN` (sign bit only). If a NULL written as one type is *byte-reinterpreted* as the other, the resulting value is **defined** (and meaningless): a UInt32 NULL becomes Int32 `−1`, an Int32 NULL becomes UInt32 `2 147 483 648`, etc.

### Worked example: diagnosing a NULL-loss bug with `@statistics`

In May 2026, the t060 BAG snapshot regression was producing 407 301 of 1 138 872 `adres` rows at coordinate `(−0.001, −0.001)` instead of the proper "no geometry" of the 19.x reference (which had `POINT EMPTY` / NaN). The cfg uses an `rdc_mm` ipoint grid (cell size 0.001 m, origin at 0), so the dpoint `(−0.001, −0.001)` corresponds to the ipoint `(−1, −1)`.

`−1` is **not** the Int32 NULL sentinel (`INT32_MIN = −2 147 483 648`). It *is* what you get when you reinterpret `0xFFFFFFFF` (the UInt32 NULL sentinel) through an Int32 lens. So the working hypothesis was:

> Somewhere in the rjoin chain, a UInt32 NULL row-relation is being byte-cast through to the result point's Int32 components instead of being translated to per-component INT32_MIN.

To confirm without re-writing the gpkg every iteration, diagnostic intermediates were added to `adres` with `DisableStorage = "True"`:

```dms
attribute<bool>  dbg_vbo_isNull       := IsNull(impl/nummeraanduiding_met_geom/vbo_point),    DisableStorage = "True";
attribute<bool>  dbg_lp_src_isNull    := IsNull(impl/nummeraanduiding_met_geom/lp/point_src), DisableStorage = "True";
attribute<bool>  dbg_geom_mm_isNull   := IsNull(geometry_mm),                                 DisableStorage = "True";
attribute<int32> dbg_geom_X_mm        := pointcol(geometry_mm),                               DisableStorage = "True";
attribute<int32> dbg_geom_Y_mm        := pointrow(geometry_mm),                               DisableStorage = "True";
```

Then queried via [`GeoDmsRun … @statistics …`](User-Guide-GeoDMS-RUN#item-action-commands--):

```
GeoDmsRun.exe /S1 /S2 /S3 cfg.dms @file diag.txt @statistics ^
    .../adres/dbg_vbo_isNull ^
    .../adres/dbg_lp_src_isNull ^
    .../adres/dbg_geom_mm_isNull ^
    .../adres/dbg_geom_X_mm ^
    .../adres/dbg_geom_Y_mm
```

Output (abridged):

```
dbg_vbo_isNull       true: 0          false: 1,138,872
dbg_lp_src_isNull    true: 0          false: 1,138,872
dbg_geom_mm_isNull   true: 0          false: 1,138,872
dbg_geom_X_mm        Minimum: -1      Maximum: 171,423,377    #Nulls: 0
dbg_geom_Y_mm        Minimum: -1      Maximum: 479,558,859    #Nulls: 0
```

Reading these:

- `vbo_point` was expected NULL for orphan addresses (no matching verblijfsobject); it's **never** NULL.
- `lp/point_src` was expected NULL when the rjoin can't find a matching ligplaats; it's **never** NULL either.
- `dbg_geom_X_mm`'s minimum is `−1`, **not** `INT32_MIN` — and `#Nulls = 0`. The hypothesis is confirmed: the rjoin's no-match path is producing defined ipoint components of `−1`, which is `0xFFFFFFFF` (UInt32 NULL) reinterpreted as Int32.

The bug is therefore in `rjoin`'s handling of the no-match case for point-typed source attributes: the internal UInt32 row-relation NULL bytes are flowing through to the Int32 point components instead of being translated to per-component `INT32_MIN`. Downstream `MakeDefined(vbo_point, lp/point, sp/point)` then picks the `(−1, −1)` "defined" value over the genuinely NULL fallbacks, and the gpkg writer emits `POINT(−0.001 −0.001)` instead of `POINT EMPTY`.

**Lesson:** When debugging NULL propagation, `@statistics` on `IsNull(...)`-typed and component-extracted (`pointcol` / `pointrow`) intermediates is a very fast way to locate where a NULL gets converted to a defined-but-garbage value. Compare the observed minimum against the table above to identify *which* type's NULL sentinel was reinterpreted.