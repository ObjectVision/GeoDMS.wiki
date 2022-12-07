---
title: District
permalink: /District/
---

*[Grid functions](/Grid_functions "wikilink") district*

## syntax

-   district(*grid_data_item*)

## definition

The district function is used to find **adjacent** (**horizontal &
vertical, not diagonal**) grid cell values with the **same values**.

district(*grid_data_item*) results in a new uint32 [domain
unit](/domain_unit "wikilink"), with a generated
[subitem](/subitem "wikilink") Districts.

If two adjacent cells have the same value in the *grid_data_item*
[argument](/argument "wikilink"), they will get the same district value.

The Districts [attribute](/attribute "wikilink") has the the same
[domain unit](/domain_unit "wikilink") as the *grid_data_item* and
contains a [relation](/relation "wikilink") to each district (zero
based).

## description

In earlier versions of the [GeoDMS](/GeoDMS "wikilink") adjacency was
also defined in diagonal directions, use the
[district_8](/district_8 "wikilink") function defines adjacent also in
diagonal directions. .

## applies to

-   [attribute](/attribute "wikilink") *grid_data_item* with uin8 or
    unit32 [value type](/value_type "wikilink")

## conditions

The domain unit of the *grid_data_item* [argument](/argument "wikilink")
must be a Point [value type](/value_type "wikilink") of the group
CanBeDomainUnit.

## since version

5.15

## example

[`unit`](/unit "wikilink")<uint32>` unit_district := `**`district`**`(sourcegrid);`

|            |
|------------|
| sourcegrid |
| null       |
| 0          |
| 0          |
| 1          |
| 0          |

*Table GridDomain, nr of rows = 5, nr of cols = 5*

|                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------|
| **unit_district/districts**                                                                                                                      |
| <span style="font-style: normal">**nu<span>ll</span>** </span>                                                                                   |
| <span><span style="font-style: normal">**0**</span></span>                                                                                       |
| <span><span style="font-style: normal">**0**</span></span>                                                                                       |
| <span><font color="#99cc00"><span><font color="#00ffff"><span><span style="font-style: normal">**5**</span></span> </font></span> </font></span> |
| <span><font color="#00ff00"><span><span style="font-style: normal">**7**</span></span> </font></span>                                            |

*Table GridDomain, nr of rows = 5, nr of cols = 5*

## see also

-   [district_8](/district_8 "wikilink")