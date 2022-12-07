---
title: Overlay
permalink: /Overlay/
---

*[Relational functions](/Relational_functions "wikilink") overlay*

## syntax

-   overlay(*a*, *domainunit*, *container*)
-   overlay32(*a*, *domainunit*, *container*)

## definition

overlay(*a*, *domainunit*, *container*) results in a new uint16 [domain
unit](/domain_unit "wikilink"). overlay32(*a*, *domainunit*,
*container*) results in a new uint32 [domain
unit](/domain_unit "wikilink")

The first [argument](/argument "wikilink") *a* contains the names of the
source [attributes](/attribute "wikilink"). These
[attributes](/attribute "wikilink") need to be configured in the
[container](/container "wikilink") [argument](/argument "wikilink") .
Argument *domainunit* is the [domain unit](/domain_unit "wikilink") of
the source and the resulting [attributes](/attribute "wikilink").

The overlay(32) functions results in the following subitems:

-   a [subitem](/subitem "wikilink") UnionData is generated for this
    [domain unit](/domain_unit "wikilink"), containing different [index
    numbers](/index_numbers "wikilink") of this [domain
    unit](/domain_unit "wikilink") for each unique combinations of the
    occurring values in the source [attributes](/attribute "wikilink").
-   [subitems](/subitem "wikilink") for each name of the source
    [attributes](/attribute "wikilink") from the argument *a*. These
    subitems contain [relations](/relation "wikilink") to the
    [domain](/domain "wikilink") of the
    [attributes](/attribute "wikilink") need configured in the
    [container](/container "wikilink") [argument](/argument "wikilink").

## description

The overlay(32) function is for example used to create unique regions in
the [discrete allocation](/Discrete_Allocation "wikilink") function. In
the [GeoDMS](/GeoDMS "wikilink") the [unique](/unique "wikilink")
function is used to find the unique values of one
[attributes](/attribute "wikilink"), the overlay(32) function can be
used for multiple [attributes](/attribute "wikilink").

## applies to

-   [attribute](/attribute "wikilink") *a* with string [value
    type](/value_type "wikilink")
-   [domain unit](/domain_unit "wikilink") *domainunit* with [value
    type](/value_type "wikilink") from group CanBeDomainUnit
-   [container](/container "wikilink") *container* with as subitems the
    [attributes](/attribute "wikilink") to be overlayed. For each entry
    in the [argument](/argument "wikilink") *a* an
    [attribute](/attribute "wikilink") with the same name need to be
    configured with a uint8 or unit16 [value
    type](/value_type "wikilink") and with *domainunit*
    [argument](/argument "wikilink") as their [domain
    units](/domain_unit "wikilink").

## conditions

The [domain unit](/domain_unit "wikilink") of all
[attributes](/attribute "wikilink") to be overlayed need to match.
[Null](/null "wikilink") values are not allowed in the source
[attributes](/attribute "wikilink").

## since version

5.51

## example

[`unit`](/unit "wikilink")<uint8>` OverlayRegios: nrofrows = 2`
`{`
`   `[`attribute`](/attribute "wikilink")<string>` names: ['NoordZuid', 'OostWest'];`
`}`
[`container`](/container "wikilink")` OverlayGrids`
`{`
`   `[`attribute`](/attribute "wikilink")<uint8>` NoordZuid (GridDomain): `[`StorageName`](/StorageName "wikilink")` = "%projdir%/data/overlayNZ.asc";`
`   `[`attribute`](/attribute "wikilink")<uint8>` OostWest  (GridDomain): `[`StorageName`](/StorageName "wikilink")` = "%projdir%/data/overlayOW.asc";`
`}`
[`unit`](/unit "wikilink")<uint16>` NoordZuidOostWest := `**`overlay`**`(OverlayRegios/names, GridDomain, OverlayGrids);`

|     |
|-----|
|     |
|     |
| 0   |
| 1   |
| 1   |
| 1   |

*GridDomain, nr of rows = 5, nr of cols = 5*

*OostWest:*

|     |
|-----|
|     |
|     |
| 0   |
| 0   |
| 0   |
| 0   |

*GridDomain, nr of rows = 5, nr of cols = 5*

*NoordZuidOostWest/UnionData:*

|       |
|-------|
|       |
|       |
| **0** |
| **1** |
| **1** |
| **1** |

*GridDomain, nr of rows = 5, nr of cols = 5*

## see also

full configuration example: [Overlay versus
Combine_data](/Overlay_versus_Combine_data "wikilink")