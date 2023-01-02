---
title: Simplify geometry
permalink: /Simplify_geometry/
---

*[Configuration examples](/Configuration_examples "wikilink") Simplify
geometry*

## introduction

The script presents an example how you can simplify the geometry of a
polygon. It will delete convex points from the geometry. Compare it with
putting a rubber band around the shape, see also [convex
hull](https://en.wikipedia.org/wiki/Convex_hull)

To what extent the simplifying is executed depends on the amount of
iterations implemented.

*Tip: use the [sequence2points](/sequence2points "wikilink") function
and take the maximum value for ordinal, you'll get the maximum amount of
points for a single [polygon](/polygon "wikilink"). This is the
theoretical maximum amount of iterations necessary.*

Since [GeoDMS](/GeoDMS "wikilink") version 7.408 you can use the
[bg_simplify_polygon](/bg_simplify_polygon "wikilink") function to
simplify a [polygon](/polygon "wikilink") and since 8.031 the
[bg_simplify_linestring](/bg_simplify_linestring "wikilink") function to
simplify an [arc](/arc "wikilink").

We advice to use these functions, the following example can still be
used but is not advised.

## example

`container Simplified := Simplify(iter_domain, 50);  `<span style="color:#008800">`// domain and number of iterations `</span>
` `
[`template`](/template "wikilink")` Simplify`
`{`
`   `<span style="color:#008800">`//  begin case parameters`</span>
`   `[`unit`](/unit "wikilink")<uint32>` iter_domain;`
`   `[`parameter`](/parameter "wikilink")<uint32>` nrIterations;`
`   `<span style="color:#008800">`//  end case parameters`</span>
`   `
`   `[`unit`](/unit "wikilink")<uint32>` iter := range(uint32, 0, nrIterations)`
`   {`
`      `[`attribute`](/attribute "wikilink")<string>` name     := 'I' + string(id(.));`
`      `[`attribute`](/attribute "wikilink")<string>` PrevName := MakeDefined(name[id(.)-1], 'StartingState');`
`   }`

`   `[`container`](/container "wikilink")` StartingState `
`   {`
`      `[`unit`](/unit "wikilink")<uint32>` NextValue := sequence2points(iter_domain/geometry_rd);`
`   }`

`   container Iters    := for_each_ne(Iter/name, 'IterT('+Iter/PrevName+', iter_domain)');`
`   container LastIterI:= =last('Iters/'+Iter/name);`
`           `
`  `[`template`](/template "wikilink")` IterT `
`  {`
`       `<span style="color:#008800">`//  begin case parameters`</span>
`       `[`container`](/container "wikilink")` PrevIterator;`
`       `[`unit`](/unit "wikilink")<uint32>` domain;`
`       `<span style="color:#008800">`//  end case parameters`</span>

`       `[`unit`](/unit "wikilink")<uint32>`  PrevValue   := PrevIterator/NextValue;`
`       `[`container`](/container "wikilink")`     ConvexHullT := MakeConvexHullT(domain, PrevValue);`
`       `[`unit`](/unit "wikilink")<uint32>`  NextValue   := ConvexHullT/sequence/Convex_hull_points;`
`  }`

`  `[`container`](/container "wikilink")` MakeFinal `
`   {`
`      `[`unit`](/unit "wikilink")` `<uint32>` domain_with_endpoints := union_unit(iter_domain, LastIter/NextValue)`
`      {`
`         `[`attribute`](/attribute "wikilink")<geometries/rdc>` point      := union_data(., LastIter/NextValue/point, first(LastIter/NextValue/point, LastIter/NextValue/SequenceNr));`
`         `[`attribute`](/attribute "wikilink")<uint32>`         SequenceNr := union_data(., LastIter/NextValue/SequenceNr, ID(Iteratie_domain));`
`       }`
`      `[`attribute`](/attribute "wikilink")<geometries/rdc>` convex_hull (iter_domain, poly) := points2sequence(domain_with_endpoints /point, domain_with_endpoints /SequenceNr);`
`    }`
`   `
`  `[`template`](/template "wikilink")` MakeConvexHullT`
`   {`
`       `<span style="color:#008800">`//  begin case parameters`</span>
`        `[`unit`](/unit "wikilink")<uint32>` domain;`
`        `[`unit`](/unit "wikilink")<uint32>` seq;`
`       `<span style="color:#008800">`//  end case parameters`</span>

`        `[`unit`](/unit "wikilink")<uint32>` sequence := seq`
`        {`
`           `[`attribute`](/attribute "wikilink")<geometries/rdc>`  point              := seq/point;`
`           `[`attribute`](/attribute "wikilink")<uint32>`          SequenceNr         := seq/SequenceNr;`

`           `[`attribute`](/attribute "wikilink")<uint32>`          min_index (domain) := min_index(id(.), SequenceNr);`
`           `[`attribute`](/attribute "wikilink")<uint32>`          max_index (domain) := max_index(id(.), SequenceNr);`

`           `[`attribute`](/attribute "wikilink")<bool>`            IsFirst  := id(.) == min_index[SequenceNr];`
`           `[`attribute`](/attribute "wikilink")<bool>`            IsLast   := id(.) == max_index[SequenceNr];`
`           `[`attribute`](/attribute "wikilink")<uint32>`          prev_id  := IsFirst ? rjoin(SequenceNr, id(domain), max_index) : ID(.)-1;`
`           `[`attribute`](/attribute "wikilink")<uint32>`          next_id  := Islast  ? rjoin(SequenceNr, id(domain), min_index) : ID(.)+1;`
`           `[`attribute`](/attribute "wikilink")<geometries/rdc>`  A        := point[prev_id];`
`           `[`attribute`](/attribute "wikilink")<geometries/rdc>`  B        := point;`
`           `[`attribute`](/attribute "wikilink")<geometries/rdc>`  C        := point[next_id];`
`           `[`attribute`](/attribute "wikilink")<geometries/rdc>`  p        := B - A;`
`           `[`attribute`](/attribute "wikilink")<geometries/rdc>`  q        := C - B;`

`           `[`attribute`](/attribute "wikilink")<float32>`         Px       := pointcol(P);`
`           `[`attribute`](/attribute "wikilink")<float32>`         Py       := pointrow(P);`
`           `[`attribute`](/attribute "wikilink")<float32>`         Qx       := pointcol(Q);`
`           `[`attribute`](/attribute "wikilink")<float32>`         Qy       := pointrow(Q);`
`           `
`           `[`attribute`](/attribute "wikilink")<float32>`         det      := Px*Qy - Py*Qx;`
`           `
`           `[`unit`](/unit "wikilink")<uint32>` Convex_hull_points := subset(det <= 0f && (point != rjoin(prev_id, id(.), point)))`
`           {`
`              `[`attribute`](/attribute "wikilink")<geometries/rdc>` point       := ../point[nr_OrgEntity];`
`              `[`attribute`](/attribute "wikilink")<uint32>`         SequenceNr  := ../SequenceNr[nr_OrgEntity];`
`           }`
`      }`
`   }`
`}`