---
title: Two-dimensional domain
permalink: /Two-dimensional_domain/
---

In a two-dimensional [domain unit](/domain_unit "wikilink") each element
represents the value of a cell in a two-dimensional structure.

The id of each cell consists of a coordinate with a row and a column
position. in the [GeoDMS](/GeoDMS "wikilink") the word grid is often
used for a two-dimensional domain.

Most grids in GeoDMS projects are configured with an spoint [value
type](/value_type "wikilink") (if the maximum value of each coordinate
is 32.767) or an ipoint [value type](/value_type "wikilink") (if the
maximum value for each coordinate is more than 32.767). It is advised to
use [value types](/Value_Type "wikilink") with smaller sizes if possible
and only bigger sizes if necessary.

## example

The following example presents the configuration of a non-geographical
grid domain, used as kernel in a [potential](/potential "wikilink")
[expression](/expression "wikilink"):

[`unit`](/unit "wikilink")<spoint>` pot5km :=`
`   `[`range`](/range "wikilink")`(`
`       `[`spoint`](/spoint "wikilink")
`      ,point(-`[`int16`](/int16 "wikilink")`(5),-`[`int16`](/int16 "wikilink")`(5)),`[`point`](/point "wikilink")`(`[`int16`](/int16 "wikilink")`(6),`[`int16`](/int16 "wikilink")`(6))`
`   );`

The pot5km configures a grid domain of 11 \* 11 cells. The
[range](/range "wikilink") function is used to define the
[cardinality](/cardinality "wikilink") of this
[domain](/domain_unit "wikilink").

## geographic grid domains

Grids often describe a geographic area. In these cases, except from the
cardinality, also how the grid relates to the earth's surface (the
projection information) need to be configured for a [geographic domain
unit](/Grid_Domain "wikilink").