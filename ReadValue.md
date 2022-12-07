---
title: ReadValue
permalink: /ReadValue/
---

*[File, Folder and Read
functions](/File,_Folder_and_Read_functions "wikilink") ReadValue*

## syntax

-   ReadValue(*source*, *valuetype*, *startposition*)

## definition

ReadValue(*source*, *valuetype*, *startposition*) results in a **single
[parameter](/parameter "wikilink") value**, read from the *source*
[argument](/argument "wikilink").

The second [argument](/argument "wikilink") *valuetype* configures the
[value type](/value_type "wikilink") of the resulting
[parameter](/parameter "wikilink")

The third [argument](/argument "wikilink") *startposition* configures
the read position in the *source*. Spaces/tabs are used as delimiter.

The numbering of the positions is counted from left to right, meaning
position two is the position of the second character in the first row.

The ReadValue function also generates a uint32
[parameter](/parameter "wikilink") [subitem](/subitem "wikilink"),
called ReadPos. This [parameter](/parameter "wikilink") indicates the
position of the next value after the value being read by the ReadValue
function, see the example.

## description

The ReadValue function is used to read a specific value from a text
file, like an ini file.

Use the [ReadArray](/ReadArray "wikilink") function to read whole rows
from a text file.

## applies to

-   [parameter](/parameter "wikilink") *source* with string [value
    type](/value_type "wikilink")
-   *valuetype* can be any [value type](/value_type "wikilink")
-   [parameter](/parameter "wikilink") *startposition* with uint32
    [value type](/value_type "wikilink")

## example

[`container`](/container "wikilink")` ReadValue`
`{`
`   `[`parameter`](/parameter "wikilink")<string>`  file: StorageName = "%projDir%/data/text.txt",  StorageType = "str";`

`   `[`parameter`](/parameter "wikilink")<uint32>`  Value1 := `**`ReadValue`**`(file, uint32,  0);              `*`result`` ``=`` ``6`*
`   `[`parameter`](/parameter "wikilink")<float32>` Value2 := `**`ReadValue`**`(file, float32, Value1/ReadPos); `*`result`` ``=`` ``9.02`*
`   `[`parameter`](/parameter "wikilink")<string>`  Value3 := `**`ReadValue`**`(file, string,  Value2/ReadPos); `*`result`` ``=`` ``Test`*
`   `[`parameter`](/parameter "wikilink")<bool>`    Value4 := `**`ReadValue`**`(file, bool,    Value3/ReadPos); `*`result`` ``=`` ``True`*
`   `[`parameter`](/parameter "wikilink")<uint32>`  Value5 := `**`ReadValue`**`(file, uint32,  Value4/ReadPos); `*`result`` ``=`` ``25000`*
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

## see also

-   [ReadArray](/ReadArray "wikilink")
-   [ReadElems](/ReadElems "wikilink")
-   [ReadLines](/ReadLines "wikilink")