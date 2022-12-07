---
title: Rotate_Scale_Shear a grid
permalink: /Rotate_Scale_Shear_a_grid/
---

*[Configuration examples](/Configuration_examples "wikilink")
Rotate_Scale_Shear a grid*

## introduction

The script presents an example how you can rotate, stretch and shear a
raster domain.

## example

[`container`](/container "wikilink")` Geography`
`{`
`    `[`unit`](/unit "wikilink")<fpoint>` rdc_meter: range = "[{300000, 0}, {625000, 280000})"; `
`}`
[`container`](/container "wikilink")` parameters`
`{`
`    `[`unit`](/unit "wikilink")<float32>` meter := BaseUnit('meter', float32);`
`    `[`parameter`](/parameter "wikilink")<meter>` gridsize := 1000[meter];`
`                                               `
`    `[`parameter`](/parameter "wikilink")<meter>` NL_grid_X_min := 270000[meter];`
`    `[`parameter`](/parameter "wikilink")<meter>` NL_grid_Y_min := 325000[meter];`
`   `
`    `[`parameter`](/parameter "wikilink")<meter>` X_org := (     0f + (NL_grid_Y_min / 2f))[meter];`
`    `[`parameter`](/parameter "wikilink")<meter>` Y_org := (375000f - (NL_grid_X_min / 2f))[meter];`
`   `
`    `[`parameter`](/parameter "wikilink")<uint32>` aantalkolommen := value(((NL_grid_Y_min + NL_grid_X_min)*(sqrt(2f) / 2f)) / gridsize, uint32);`
`    `[`parameter`](/parameter "wikilink")<uint32>` aantalrijen    := value(((NL_grid_Y_min + NL_grid_X_min)*(sqrt(2f) / 2f)) / gridsize, uint32);`
`   `
`    `[`parameter`](/parameter "wikilink")<float32>` shear_factor     := 0.5f;`
`    `[`parameter`](/parameter "wikilink")<float32>` rotation_angle   := (pi() / 4d)[float32];   `<span style="color:#008800">`// in radial=45 degrees `</span>
`    `[`parameter`](/parameter "wikilink")<float32>` X_stretch_factor := gridsize;`
`    `[`parameter`](/parameter "wikilink")<float32>` Y_stretch_factor := gridsize;`
`}`

[`unit`](/unit "wikilink")<fpoint>` domain; `
[`unit`](/unit "wikilink")<spoint>` rotated_grid_domain := range(domain, point(0s, 0s), point(parameters/aantalkolommen[int16], parameters/aantalrijen[int16]));`

[`unit`](/unit "wikilink")<spoint>` conversion_matrix := range(spoint, point(0s,0s), point(2s,2s))`
`,  `[`Using`](/Using "wikilink")` = "parameters"`
`{`
`    `[`attribute`](/attribute "wikilink")<float32>` A_stretch  := union_data(., Y_stretch_factor, 0f, 0f, X_stretch_factor);`
`    `[`attribute`](/attribute "wikilink")<float32>` B_shear    := union_data(., 1f, shear_factor, 0f, 1f);`
`    `[`attribute`](/attribute "wikilink")<float32>` C_rotation := union_data(., cos(rotation_angle), sin(rotation_angle), -sin(rotation_angle), cos(rotation_angle));`
`    `[`attribute`](/attribute "wikilink")<float32>` AxB        := matr_mul(A_stretch, B_shear,.);`
`    `[`attribute`](/attribute "wikilink")<float32>` AxBxC      := matr_mul(AxB, C_rotation,.);`
`    `[`attribute`](/attribute "wikilink")<float32>` Result     := AxBxC;`
`}`

[`unit`](/unit "wikilink")<upoint>` grid_coords := range(upoint, point(0,0), point(2, #rotated_grid_domain))`
`{`
`   `[`attribute`](/attribute "wikilink")<float32>` rotated_grid := union_data(., PointCol(id(rotated_grid_domain))[float32], PointRow(id(rotated_grid_domain))[float32]);`
`   `[`attribute`](/attribute "wikilink")<float32>` rd           := matr_mul(conversion_matrix/Result, rotated_grid, .);`
`}`

[`unit`](/unit "wikilink")<uint32>` grid_domain := range(uint32, 0, #rotated_grid_domain)`
`,  `[`Using`](/Using "wikilink")`      = "parameters"`
`,  `[`DialogData`](/DialogData "wikilink")` = "rotated_grid_rd"`
`,  `[`DialogType`](/DialogType "wikilink")` = "map"`
`{ `
`   `[`attribute`](/attribute "wikilink")<Geography/rdc_meter>` rotated_grid_rd  := point(first(grid_coords/rd, pointcol(id(grid_coords))[.]) + Y_org, last(grid_coords/rd, pointcol(id(grid_coords))[.]) + X_org, geography/rdc_meter);`
`}`