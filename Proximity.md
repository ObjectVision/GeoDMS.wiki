---
title: Proximity
permalink: /Proximity/
---

*[Grid functions](/Grid_functions "wikilink") proximity*

## syntax

-   proximity(*grid_data_item*, *kernel*)

## definition

proximity(*grid_data_item*, *kernel*) results in a
**[convolution](/convolution "wikilink")** of a *grid_data_item* and a
*[kernel](/kernel "wikilink")*.

For each cell in the *grid_data_item*, the values of the cell and it's
neighbourhood cells are multiplied with the corresponding values in the
[kernel](/kernel "wikilink") taking that cell as the focal point in the
[kernel](/kernel "wikilink"). The resulting cell value is the
**maximum** of these multiplications.

The resulting [value type](/value_type "wikilink") is float32 or
float64, based on the [value type](/value_type "wikilink") of the
*grid_data_item*. The resulting [domain unit](/domain_unit "wikilink")
is the [domain unit](/domain_unit "wikilink") of the *grid_data_item*
[attribute](/attribute "wikilink").

Because the proximity function uses a [Fast Fourier
Transformation](https://nl.wikipedia.org/wiki/Fast_Fourier_transform),
[calculating results is fast](/Expression "wikilink") even with large
[kernels](/kernel "wikilink").

In other GIS software this operation is also known as the [focal
statistics](http://webhelp.esri.com/arcgisdesktop/9.3/index.cfm?TopicName=Focal%20Statistics),
statistic type: MAXIMUM

## description

See [potential with kernel](/potential_with_kernel "wikilink") for more
information on how to configure different [kernels](/kernel "wikilink").

## applies to

-   [attribute](/attribute "wikilink") *grid_data_item* with float32 or
    float64 [value type](/value_type "wikilink")

## conditions

The [domain unit](/domain_unit "wikilink") of *grid_data_item* must be a
Point [value type](/value_type "wikilink") of the group CanBeDomainUnit.

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<float32>` potgrid (GridDomain) := `**`proximity`**`(float32(sourcegrid), pot3Range/RelWeight);`

|            |
|------------|
| sourcegrid |
| null       |
| 0          |
| 0          |
| 1          |
| 0          |

*GridDomain, nr of rows = 5, nr of cols = 5
*

|               |
|---------------|
| proximitygrid |
| **0**         |
| **0.18**      |
| **0.24**      |
| **0.18**      |
| **0.12**      |

*GridDomain, nr of rows = 5, nr of cols = 5*