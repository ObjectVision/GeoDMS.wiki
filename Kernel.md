---
title: Kernel
permalink: /Kernel/
---

## introduction

Kernels are used to define the size and weight of the neighborhood used
in a [Neighbourhood Potential](/Neighbourhood_Potential "wikilink")
calculation.

A kernel in the [GeoDMS](/GeoDMS "wikilink") consists of a non
geographic [grid domain](/Grid_Domain "wikilink") with a weight
[attribute](/attribute "wikilink") for this domain. This weight
[attribute](/attribute "wikilink") is used as second
[argument](/argument "wikilink") in the
[potential](/potential "wikilink") function.

Kernels are usually configured in the [GeoDMS](/GeoDMS "wikilink")
configurations.

## basic

The following kernel is also used in the [Potential with
kernel](/Potential_with_kernel "wikilink") example.

[`container`](/container "wikilink")` kernel`
`{`
`   `[`unit`](/unit "wikilink")<uint32>` Dist2Range;`
`   `[`unit`](/unit "wikilink")<spoint>` pot50km := range(spoint, point(-50s, -50s), point(51s, 51s))`
`    {`
`      `[`attribute`](/attribute "wikilink")<Dist2Range>` distMatr  := dist2(point(0s, 0s, .), Dist2Range);`
`      `[`attribute`](/attribute "wikilink")<float32>`    AbsWeight := distMatr <= 2500 ? 1f : 0f;`
`   }`
`}`

This basic kernel defines a grid with 101 \* 101 = 10.201 cells.

The distrMatr [attribute](/attribute "wikilink") calculates the square
distances from each cell towards the center cell of the grid. The
AbsWeight [attribute](/attribute "wikilink") gets the value one for each
cell at a distance of less than or equal to 50 cells and a value of zero
for cells at a distance of more than 50 cells from the center. This
AbsWeight [attribute](/attribute "wikilink") is shown in the next
figure:

[<File:Kernel> w200.png](/File:Kernel_w200.png "wikilink")

As in this AbsWeight [attribute](/attribute "wikilink") only the values
0 and 1 occur, potentials functions with such an
[attribute](/attribute "wikilink") have no distance decay weight. Each
cell in the kernel has the same weight.

## distance decay

The next example shows the configuration of an weight
[attribute](/attribute "wikilink") with a [distance decay
function](https://en.wikipedia.org/wiki/Distance_decay), in which the
weights diminish as a function of the distance:

[`attribute`](/attribute "wikilink")<float32>` AbsWeightDistDecay := distMatr <= 2500 ? 1f / float32(distMatr) : 0f;`

As the distMatr [attribute](/attribute "wikilink") calculates square
distances, this function models a [distance decay
function](https://en.wikipedia.org/wiki/Distance_decay) with an exponent
of 2. Like the basic kernel, all cells with a distance of more than 50
cells towards the center cell will get a zero value.

This AbsWeightDistDecay [attribute](/attribute "wikilink") is shown in
the next figure:

[<File:Kernel> dd w200.png](/File:Kernel_dd_w200.png "wikilink")

## relative weights

If a [potential](/potential "wikilink") function is used to spread a
certain amount over a region, it is often desirable to keep the sum of
the spreaded out amount the same as the sum of the original amount.

To achieve this, the sum of the weight values need to sum up to the
value 1. This can be achieved with a relative weight
[attribute](/attribute "wikilink") as configured in the next example.

[`attribute`](/attribute "wikilink")<float32>` RelWeight := scalesum(AbsWeightDistDecay, 1f);`