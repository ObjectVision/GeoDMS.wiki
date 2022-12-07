---
title: ReadArray
permalink: /ReadArray/
---

*[File, Folder and Read
functions](/File,_Folder_and_Read_functions "wikilink") ReadArray*

## syntax

-   ReadArray(*source*, *domainunit*, *valuetype*, *startposition*,
    *decimal-seperatorflag*)

## definition

ReadArray(*source*, *domainunit*, *valuetype*, *startposition*,
*decimal-seperatorflag*) results in an
[attribute](/attribute "wikilink"), with **row(s) of values**, read from
the *source* [argument](/argument "wikilink").

The second [argument](/argument "wikilink") *domainunit* configures the
[domain unit](/domain_unit "wikilink") of the resulting
[attribute](/attribute "wikilink")

The third [argument](/argument "wikilink") *valuetype* configures the
[value type](/value_type "wikilink") of the resulting
[attribute](/attribute "wikilink")

The fourth [argument](/argument "wikilink") *startposition* configures
the read position in the *source*. Spaces/tabs are used as delimiter.

The numbering of the positions is counted from left to right, meaning
position two is the position of the second character in the first row.

The ReadArray function also generates a uint32
[parameter](/parameter "wikilink") [subitem](/subitem "wikilink"),
called ReadPos. This [parameter](/parameter "wikilink") indicates the
position of the next value after the value being read by the ReadArray
function, see the example.

## description

The ReadArray function is used to read a specific row from a text file,
like an ini file.

Use the [ReadValue](/ReadValue "wikilink") function to read specific
values from a text file.

## applies to

-   [parameter](/parameter "wikilink") *source* with string [value
    type](/value_type "wikilink")
-   [unit](/unit "wikilink") *domainunit* with [value
    type](/value_type "wikilink") from group CanBeDomainUnit
-   *valuetype* can be any [value type](/value_type "wikilink")
-   [parameter](/parameter "wikilink") *startposition* with uint32
    [value type](/value_type "wikilink")
-   *decimal-separator*, an optional additional uint32
    [parameter](/parameter "wikilink") or
    [literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
    with two possible values:
    -   *0* (default value): indicates a point is interpreted as decimal
        seperator
    -   *1*: indicates a comma is interpreted as decimal seperator.

## example

[`container`](/container "wikilink")` ReadArray`
`{`
`   `[`parameter`](/parameter "wikilink")<string>`  file:  StorageName = "%projDir%/data/text.txt",  StorageType = "str";`

`   `[`unit`](/unit "wikilink")<uint32>` HDomain: nrofrows = 4;`
`   `[`unit`](/unit "wikilink")<uint32>` BDomain: nrofrows = 6;`

`   `[`attribute`](/attribute "wikilink")<string>` Header   (HDomain) := `**`ReadArray`**`(File, HDomain, string, 0);`
`   `[`attribute`](/attribute "wikilink")<string>` BodyRow1 (BDomain) := `**`ReadArray`**`(File, BDomain, string, Header/ReadPos);`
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

|            |
|------------|
| **Header** |
| **6**      |
| **9.02**   |
| **Test**   |
| **True**   |

*HDomain, nr of rows = 4*

|              |
|--------------|
| **BodyRow1** |
| **25000**    |
| **27500**    |
| **11000**    |
| **6100**     |
| **14400**    |
| **300**      |
| **70**       |

*BDomain, nr of rows = 6*

## see also

-   [ReadValue](/ReadValue "wikilink")
-   [ReadElems](/ReadElems "wikilink")
-   [ReadLines](/ReadLines "wikilink")