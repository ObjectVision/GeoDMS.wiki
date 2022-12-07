---
title: AsItemList
permalink: /AsItemList/
---

*[String functions](/String_functions "wikilink") AsItemList*

## syntax

-   AsItemList(*string_dataitem*)
-   AsItemList(*string_dataitem*, *relation*)

## definition

-   AsItemList(*string_dataitem*) results in a string
    [parameter](/parameter "wikilink") with **all values** of
    *string_dataitem*, **comma delimited**.
-   AsItemList(*string_dataitem*, *relation*) results in a string
    [attribute](/parameter "wikilink") with all values of
    *string_dataitem*, , comma delimited, grouped by the
    [relation](/relation "wikilink") [data item](/data_item "wikilink").
    The [domain unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    *[relation](/relation "wikilink")*
    [attribute](/attribute "wikilink").

## applies to

-   [data items](/data_item "wikilink") *string_dataitem* with string
    [value type](/value_type "wikilink")
-   [relation](/relation "wikilink") with [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## conditions

The [domain units](/domain_unit "wikilink") of
[arguments](/argument "wikilink") *string_dataitem* and *relation* must
match.

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<string>` CityListParam     := `**`AsItemList`**`(City/Name);  result = 'Groningen,Delfzijl,Winschoten,Leeuwarden,Dokkum,Bolsward,Emmen,Assen,Hoogeveen' `
[`attribute`](/attribute "wikilink")<string>` CityList (Region) := `**`AsItemList`**`(City/Name, City/Region_rel);`

|              |               |
|--------------|---------------|
| City/Name    | City/RegionNr |
| 'Groningen'  | 0             |
| 'Delfzijl'   | 0             |
| 'Winschoten' | 0             |
| 'Leeuwarden' | 1             |
| 'Dokkum'     | 1             |
| 'Bolsward'   | 1             |
| 'Emmen'      | 2             |
| 'Assen'      | 2             |
| 'Hoogeveen'  | 2             |

*domain City, nr of rows = 9*

|                                     |
|-------------------------------------|
| **CityList**                        |
| **'Groningen,Delfzijl,Winschoten**' |
| **'Leeuwarden,Dokkum,Bolsward**'    |
| **'Emmen,Assen,Hoogeveen**'         |

*domain Region, nr of rows = 3*

## see also

-   [AsList](/AsList "wikilink")
-   [AsExprList](/AsExprList "wikilink")
-   [AsDataString](/AsDataString "wikilink")