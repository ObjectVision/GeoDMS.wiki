---
title: CopyFile
permalink: /CopyFile/
---

*[File, Folder and Read
functions](/File,_Folder_and_Read_functions "wikilink") CopyFile*

## syntax

-   CopyFile(*source_filename*, *target_filename*)

## definition

CopyFile(*source_filename*, *target_filename*) **copies** the
*source_filename* to the *target_filename*.

If the *target_filename* already exists, **it will be overwritten** (the
[InitFile](/InitFile "wikilink") function does not overwrite an existing
*target_filename*)

## description

In the [GeoDMS](/GeoDMS "wikilink") use forward slashes(/) in path names
in stead of backward slashes.

## applies to

[data items](/data_item "wikilink") or
[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
*source_filename* and *target_filename* with string [value
type](/value_type "wikilink")

## conditions

The *source_filename* must exist, if not an error is generated.

The folder of the *target_filename* to which the file is copied will be
created, if it did not already exists.

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<string>` CopyFile := `**`CopyFile`**`('c:/tmp/test.txt', 'd:/tmp/test.txt');      `

*result: updating this item copies the source file c:/tmp/test.txt to
the target file d:/tmp/test.txt, even if the targetfile does not
exists.*

## see also

-   [InitFile](/InitFile "wikilink")
-   [CreateFile](/CreateFile "wikilink")