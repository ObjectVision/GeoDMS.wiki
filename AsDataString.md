---
title: AsDataString
permalink: /AsDataString/
---

*[String functions](/String_functions "wikilink") AsDataString*

## syntax

-   AsDataString(*string_dataitem*)

## definition

-   AsDataString(*string_dataitem*) results in a string
    [parameter](/parameter "wikilink") with **all values** of
    *string_dataitem*, **comma delimited** and **single quoted**.

## applies to

-   [data item](/data_item "wikilink") *string_dataitem* with string
    [value type](/value_type "wikilink")

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<string>` CityListParam := `**`AsDataString`**`(City/Name);  result = 'Groningen,Delfzijl,Winschoten,Leeuwarden,Dokkum,Bolsward,Emmen,Assen,Hoogeveen' `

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

## see also

-   [AsList](/AsList "wikilink")
-   [AsExprList](/AsExprList "wikilink")
-   [AsItemList](/AsItemList "wikilink")