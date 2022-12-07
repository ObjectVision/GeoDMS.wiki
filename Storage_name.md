---
title: Storage name
permalink: /Storage_name/
---

*[File, Folder and Read
functions](/File,_Folder_and_Read_functions "wikilink") storage_name*

## syntax

-   storage_name(*item_with_storage*)

## definition

storage_name(*item_with_storage*) results in a string
[parameter](/parameter "wikilink") with the **value of the
[StorageName](/StorageName "wikilink")
[property](/property "wikilink")** configured for the
*item_with_storage*.

[Placeholders](/Folders_and_Placeholders "wikilink") are expanded in the
result.

## applies to

-   [tree item](/tree_item "wikilink") *item_with_storage* with a
    configured storage.

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<uint8>`  grid_with_testdata (units/grid_testUnit): StorageName = "%projdir%/data/testgrid.asc";  `
[`parameter`](/parameter "wikilink")<string>` storage_name := `**`storage_name`**`(grid_with_testdata);`

*result: storage_name = 'c:/geodms/tst/operator/data/testgrid.asc*'

## see also

-   [PropValue](/PropValue "wikilink")