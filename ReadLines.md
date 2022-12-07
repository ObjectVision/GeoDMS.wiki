---
title: ReadLines
permalink: /ReadLines/
---

*[File, Folder and Read
functions](/File,_Folder_and_Read_functions "wikilink") ReadLines*

## syntax

-   ReadLines(*source*, *domainunit*, *startposition*)

## definition

ReadLines(*source*, *domainunit*, *startposition*) results in a [data
item](/data_item "wikilink"), with the **concatenation of the values of
the rows** of the *source* [argument](/argument "wikilink").

The second [argument](/argument "wikilink") *domainunit* configures the
[domain unit](/domain_unit "wikilink") of the resulting [data
item](/data_item "wikilink"), for [parameters](/parameter "wikilink")
this [argument](/argument "wikilink") is [void](/void "wikilink").

The third [argument](/argument "wikilink") *startposition* configures
the read position in the *source*.

The number of lines read is defined by the number of elements of the
[domain unit](/domain_unit "wikilink"). In the resulting [data
item](/data_item "wikilink") the delimiter between each value is the
string representation of the tab character (\\t).

The ReadLines function also generates a uint32
[parameter](/parameter "wikilink") [subitem](/subitem "wikilink"),
called ReadPos. This [parameter](/parameter "wikilink") indicates the
position of the next value after the value being read by the ReadLines
function, see the example.

## applies to

-   [parameter](/parameter "wikilink") *source* with string [value
    type](/value_type "wikilink")
-   [unit](/unit "wikilink") *domainunit* with [value
    type](/value_type "wikilink") from group CanBeDomainUnit
-   [parameter](/parameter "wikilink") *startposition* with uint32
    [value type](/value_type "wikilink")

## example

[`container`](/container "wikilink")` ReadLines`
`{`
`   `[`parameter`](/parameter "wikilink")<string>` file: StorageName = "%projDir%/data/text.txt",  StorageType = "str";`

`   `[`unit`](/unit "wikilink")<uint32>` BDomain: nrofrows = 6;`

`   `[`parameter`](/parameter "wikilink")<string>` Header             := `**`ReadLines`**`(file, void, 0); `*`result`` ``=`` ``6`` ``9.02`` ``Test`` ``True`*
`   `[`attribute`](/attribute "wikilink")<string>` BodyRows (BDomain) := `**`ReadLines`**`(file, BDomain, Header/ReadPos);`
`}`

|       |       |       |      |       |     |     |
|-------|-------|-------|------|-------|-----|-----|
| 6     | 9.02  | Test  | True |       |     |     |
| 25000 | 27500 | 11000 | 6100 | 14400 | 300 | 70  |
| 30000 | 32500 | 12000 | 6200 | 14500 | 320 | 72  |
| 35000 | 37500 | 13000 | 6300 | 14600 | 340 | 74  |
| 40000 | 42500 | 14000 | 6400 | 14700 | 360 | 76  |
| 45000 | 47500 | 15000 | 6500 | 14800 | 380 | 78  |
| 50000 | 52500 | 16000 | 6600 | 14900 | 400 | 80  |

*text.txt*

|                                   |
|-----------------------------------|
|                                   |
| **25000275001100061001440030070** |
| **30000325001200062001450032072** |
| **35000375001300063001460034074** |
| **40000425001400064001470036076** |
| **45000475001500065001480038078** |
| **50000525001600066001490040080** |

*BodyRows, BDomain, nr of rows = 6*

## see also

-   [ReadValue](/ReadValue "wikilink")
-   [ReadElems](/ReadElems "wikilink")
-   [ReadArray](/ReadArray "wikilink")