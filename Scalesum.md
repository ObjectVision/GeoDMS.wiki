---
title: Scalesum
permalink: /Scalesum/
---

*[Rescale functions](/Rescale_functions "wikilink") scalesum*

## syntax

-   scalesum(*proxy*, *a*)
-   scalesum(*proxy*, *relation*, *a*)

## definition

-   scalesum(*proxy*, *a*) **disaggregates** the values of
    [parameter](/parameter "wikilink") *a*, according to the
    distribution of the *proxy* [attribute](/attribute "wikilink"). The
    function results in a new [attribute](/attribute "wikilink") with
    the [values unit](/values_unit "wikilink") of
    [argument](/argument "wikilink") *a* and the [domain
    unit](/domain_unit "wikilink") of [argument](/argument "wikilink")
    *proxy*.
-   scalesum(*proxy*, *relation*, *a*) disaggregates the values of
    [attribute](/attribute "wikilink") *a*, according to the
    distribution of the *proxy* [attribute](/attribute "wikilink"),
    grouped by [relation](/relation "wikilink"). The function results in
    a new [attribute](/attribute "wikilink") with the [values
    unit](/values_unit "wikilink") of [argument](/argument "wikilink")
    *a* and the [domain unit](/domain_unit "wikilink") of
    [arguments](/argument "wikilink") *proxy* and *relation*.

## description

To avoid rounding off errors within the scalesum calculation, use a
float32 of float64 [value type](/value_type "wikilink") for
[arguments](/argument "wikilink") *proxy* and *a*.

The sum of the result will equal the given quantity *a*, provided that
the quantity can be related to any element of the disaggregated domain
with a positive proxy value.

To avoid loosing parts of the quantity, check that for each partition
the total proxy value is positive (unless the quantity is zero).

## conditions

1.  The [domain units](/domain_unit "wikilink") of
    [arguments](/argument "wikilink") *proxy* and *relation* must match.
2.  The [value type](/value_type "wikilink") of
    [arguments](/argument "wikilink") *proxy* and *a* must match.

## since version

5.15

## example

[`attribute`](/attribute "wikilink")` `<float32>` ssum_NrInh (CityDomain) := `
`   `**`scalesum`**`(`
`      City/Area `<span style="color:#008800">` // proxy variable for distribution `</span>
`     ,550f       `<span style="color:#008800">`// amount to be distributed `</span>
`   );  `

[`attribute`](/attribute "wikilink")<uint32>`  ssum_NrInh_per_region (CityDomain) := `
`   uint32(`
`      `**`scalesum`**`(`
`          City/Area`
`         ,City/Region_rel `<span style="color:#008800">` // relation from city to region `</span>
`         ,float32(Region/NrInhabitants)`
`      )`
`   );`

|           |                    |                 |            |                |                           |
|-----------|--------------------|-----------------|------------|----------------|---------------------------|
| City/Area | City/NrInhabitants | City/Region_rel |            | **ssum_NrInh** | **ssum_NrInh_per_region** |
| 2         | 550                | 0               | **120.55** | **550**        |                           |
| 0         | 525                | 1               | **100.69** | **531**        |                           |
| 1         | 300                | 2               | **49.31**  | **300**        |                           |
| 0         | 500                | 1               | **89.04**  | **493**        |                           |
| 1         | 200                | 3               | **27.40**  | **111**        |                           |
| 1         | 175                | null            | **null**   | **null**       |                           |
| null      | null               | 3               | **null**   | **88**         |                           |

*domain City, nr of rows = 7*

|                      |
|----------------------|
| Region/NrInhabitants |
| 550                  |
| 1025                 |
| 300                  |
| 200                  |
| 0                    |

*domain Region, nr of rows = 5*