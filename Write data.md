---
title: Write data
permalink: /Write_data/
---

Data is written to a file with a
[StorageManager](/StorageManager "wikilink") if:

-   At least the [StorageName](/StorageName "wikilink")
    [property](/property "wikilink") is configured to a [data
    item](/data_item "wikilink") or it's [parent
    item](/parent_item "wikilink"). Often other
    [StorageManager](/StorageManager "wikilink") properties are also
    needed/useful.
-   The [StorageManager](/StorageManager "wikilink") supports writing
    data.
-   An [expression](/expression "wikilink") is configured for the [data
    item](/data_item "wikilink"), or derived from it's [parent
    item](/parent_item "wikilink").
-   The property [DisableStorage](/DisableStorage "wikilink") is not
    configured or set or set to false (default value).
-   The property [StorageReadOnly](/StorageReadOnly "wikilink") is not
    configured or set to false (default value).

The last two properties work hierarchical, if configured to a [parent
item](/parent_item "wikilink") they also apply to each of their
[subitems](/subitem "wikilink"). They can be overruled for specific
subitems.

## example

[`container`](/container "wikilink")` WithContext`
`{`
`   `[`template`](/template "wikilink")` export`
`   {`
`      // begin case parameters       `
`      `[`parameter`](/parameter "wikilink")` `<uint32>` n;`
`      // end case parameters`

`      `[`unit`](/unit "wikilink")<uint32>` i := `[`range`](/range "wikilink")`(uint32, 0, n)`
`      ,  StorageName = "= '%LocalDataProjDir%' + `[`PropValue`](/PropValue "wikilink")`(., 'FullName') + '/i.dbf'"`
`      {`
`         `[`attribute`](/attribute "wikilink")<uint32>`  sqr  := `[`id`](/id "wikilink")`(i) `[`*`](/mul "wikilink")` `[`id`](/id "wikilink")`(i);`
`         `[`attribute`](/attribute "wikilink")<float64>` sqrt := `[`sqrt`](/sqrt "wikilink")`(`[`float64`](/float64 "wikilink")`(sqr));`
`      }`
`   }`
`   `[`container`](/container "wikilink")` exports`
`   {`
`      `[`container`](/container "wikilink")` a := export(30);`
`      `[`container`](/container "wikilink")` b := export(40);`
`   }`
`}`

## file and folder

The [StorageName](/StorageName "wikilink")
[property](/property "wikilink") configures both folder as well as file
name for the export. If the item for which the
[StorageName](/StorageName "wikilink") is configured is updated, the
resulting storage will be made. In the example a file i.dbf is written
when item i is updated. The folder consists of two components:

-   %LocalDataProjDir%, a
    [placeholder](/Folders_and_Placeholders "wikilink") referring to the
    LocalDataProjDir on your local machine
-   [PropValue](/PropValue "wikilink")(., 'FullName'), a context string
    referring to the full path of the parent of the item with the
    [StorageName](/StorageName "wikilink"). By using this context
    string, the resulting folder for the two case instantions will
    differ.

We advice to always configure both folder and file name. If no folder is
configured, the storage will be written to your %ConfigDir%. If no file
is configured, an error is generated.

Since GeoDMSVersion 7.140, it is also possible to add the %configname%
[placeholder](/Folders_and_Placeholders "wikilink") to your foldername.
This is useful if you project consists of multiple configurations (e.g.
Vesta).