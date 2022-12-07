---
title: ExistingFile
permalink: /ExistingFile/
---

*[File, Folder and Read
functions](/File,_Folder_and_Read_functions "wikilink") ExistingFile*

## syntax

-   ExistingFile(*alternative*, *filename*)

## definition

ExistingFile(alternative, filename) results in a string value with the
**full path name of the *filename*** [argument](/argument "wikilink") if
the file exists and in the *alternative*
[argument](/argument "wikilink") if the file does not exists.

If no path information is configured, the default path for both
[arguments](/argument "wikilink") is the %ConfigDir% placeholder.

## applies to

-   [data items](/data_item "wikilink") or
    [literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
    *alternative* and *filename* with string [value
    type](/value_type "wikilink")

## since version

6.026

## example

[`parameter`](/parameter "wikilink")<string>` ExistingFile := `**`ExistingFile`**`('c:/tmp/test.txt', 'd:/tmp/test.txt');      `

*result: Updating this item results in the value 'd:/tmp/test.txt' if
this file exists and if not in the value 'c:/tmp/test.txt'.*