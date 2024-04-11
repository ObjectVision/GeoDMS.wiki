*[[Geometric functions]] split_multi_linestring*

## syntax

- split_multi_linestring(*mls_dataitem*: D->*point) -> unit<uint32> { attribute<point> values(arc); attribute<D> org_rel; }

## definition

similar to [[split_polygon]], but separates linestrings according to separators, even when these linestrings are geomtrically connected.

