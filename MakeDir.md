---
title: MakeDir
permalink: /MakeDir/
---

*[File, Folder and Read
functions](/File,_Folder_and_Read_functions "wikilink") MakeDir(ectory)*

## syntax

-   MakeDir(*target_foldername*)

## definition

MakeDir(*target_foldername*) **creates a new folder**
*target_foldername*, if it does not yet exists.

## description

In the [GeoDMS](/GeoDMS "wikilink") use forward slashes(/) in path names
in stead of backward slashes.

## applies to

[data item](/data_item "wikilink") or
[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
*target_foldername* with string [value type](/value_type "wikilink")

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<string>` MakeDir := `**`MakeDir`**`('c:/tmp');`

*result: updating this parameter creates a new folder: c:\\tmp.*