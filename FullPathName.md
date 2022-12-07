---
title: FullPathName
permalink: /FullPathName/
---

*[File, Folder and Read
functions](/File,_Folder_and_Read_functions "wikilink") FullPathName*

## syntax

-   fullPathName(*item*, *folder_or_filename*)

## definition

fullPathName(*item*, *folder_or_filename*) results in the **full path
name** of the *folder_or_filename* [argument](/argument "wikilink") in
the context of the [tree item](/tree_item "wikilink") *item*
[argument](/argument "wikilink").

## description

fullPathName() is a [session-specific](/session-specific "wikilink")
function.

In the [GeoDMS](/GeoDMS "wikilink") use forward slashes(/) in path names
in stead of backward slashes.

## applies to

[argument](/argument "wikilink") *item* can be any [tree
item](/tree_item "wikilink").

[data item](/data_item "wikilink") or
[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
*folder_or_filename* with string [value type](/value_type "wikilink")

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<string>` rootfile := `**`fullPathName`**`(., '%projDir%\cfg\test.dms')`

*result: rootfile= 'C:/prj/test/cfg/test.dms' (if C:/prj/test is the
projdir)*