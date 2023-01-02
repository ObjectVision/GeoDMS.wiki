---
title: Explicit Tiling
permalink: /Explicit_Tiling/
---

## introduction

For some time/memory intensive operations, like determining the dwelling
type of each pand in the
[BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink"), an
explicit tiling of polygons is used to limit the number of objects
worked on simultaneously.

## example

[`unit`](/unit "wikilink")<uint32>` TileDomain := ='union_unit('+AsItemList('CreateTiles/LoopPolygons/'+string(CreateTiles/TileSet/name)+'/shape')+')'`
`{  `
`    `[`attribute`](/attribute "wikilink")<rdc>` geometry (poly) := ='union_data(.,'+AsItemList('CreateTiles/LoopPolygons/'+string(CreateTiles/TileSet/name)+'/shape/geometry')+')';`
`}`

[`container`](/container "wikilink")` CreateTiles`
`{`
`    `[`parameter`](/parameter "wikilink")<float32>` NrofTiles_horizontal := 5f; `
`    `[`parameter`](/parameter "wikilink")<float32>` NrofTiles_vertical   := 5f;`
`   `
`     `<span style="color:#008800">`// bounding box of The Netherlands`</span>
`    `[`parameter`](/parameter "wikilink")`<meter> x_min := 0[meter];`
`    `[`parameter`](/parameter "wikilink")<meter>` x_max := 280000[meter]; `
`    `[`parameter`](/parameter "wikilink")`<meter> y_min := 300000[meter];`
`    `[`parameter`](/parameter "wikilink")<meter>` y_max := 625000[meter];`
`   `
`    `[`parameter`](/parameter "wikilink")<meter>` x_interval := (x_max - x_min) / NrofTiles_horizontal;`
`    `[`parameter`](/parameter "wikilink")<meter>` y_interval := (y_max - y_min) / NrofTiles_vertical;`
`   `
`    `[`unit`](/unit "wikilink")<uint32>` TileSet := range(uint32, 0, uint32(NrofTiles_horizontal * NrofTiles_vertical))`
`    {`
`       `[`attribute`](/attribute "wikilink")<uint32>` values     := id(.);`
`       `[`attribute`](/attribute "wikilink")<string>` name       := 'Tile'+ string(values);`
`       `[`attribute`](/attribute "wikilink")<uint32>` row_number := values / NrofTiles_horizontal[uint32];`
`       `[`attribute`](/attribute "wikilink")<uint32>` col_number := mod(values, NrofTiles_horizontal[uint32]);`
`    }`
`   `
`    `[`container`](/container "wikilink")` LoopPolygons := for_each_ne(`
`    TileSet/name`
`   ,'CreatePolygons('+string(TileSet/values)+','+string(TileSet/row_number)+','+string(TileSet/col_number)+')'`
`    );`
`   `
`    `[`template`](/template "wikilink")` CreatePolygons`
`    {`
`   `[`parameter`](/parameter "wikilink")<uint32>` TileNumber;`
`   `[`parameter`](/parameter "wikilink")<uint32>` row_number;`
`   `[`parameter`](/parameter "wikilink")<uint32>` col_number;`
`       `
`   `[`unit`](/unit "wikilink")<uint32>` shape: nrofrows = 1`
`   {`
`      `[`attribute`](/attribute "wikilink")<rdc>` left_top     := const(point(x_min + col_number[float32]      * x_interval, y_max - row_number[float32]        * y_interval, rdc), .);`
`      `[`attribute`](/attribute "wikilink")<rdc>` right_top    := const(point(x_min + (col_number[float32]+1f) * x_interval, y_max - row_number[float32]        * y_interval, rdc), .);`
`      `[`attribute`](/attribute "wikilink")<rdc>` right_bottom := const(point(x_min + (col_number[float32]+1f) * x_interval, y_max - (row_number[float32] + 1f) * y_interval, rdc), .);`
`      `[`attribute`](/attribute "wikilink")<rdc>` left_bottom  := const(point(x_min + col_number[float32]      * x_interval, y_max - (row_number[float32] + 1f) * y_interval, rdc), .);`
`           `
`      `[`attribute`](/attribute "wikilink")<rdc>` geometry (poly) := points2sequence(pointset/point, pointset/sequence, pointset/order);`
`   }`
`       `
`   `[`unit`](/unit "wikilink")<uint32>` pointset: nrofrows = 5`
`   {`
`      `[`attribute`](/attribute "wikilink")<rdc>`    point    := union_data(., shape/left_top, shape/right_top, shape/right_bottom, shape/left_bottom, shape/left_top);`
`      `[`attribute`](/attribute "wikilink")<shape>`  sequence := const(0,., shape);`
`      `[`attribute`](/attribute "wikilink")<uint32>` order    := id(.);`
`   }`
`    }`
`}`