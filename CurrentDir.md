---
title: CurrentDir
permalink: /CurrentDir/
---

*[File, Folder and Read
functions](/File,_Folder_and_Read_functions "wikilink")
CurrentDir(ectory)*

## syntax

-   CurrentDir()

## definition

-   CurrentDir() results in a string [parameter](/parameter "wikilink")
    with the **folder of the root file of the loaded configuration**.

## description

CurrentDir() is a [session-specific](/session-specific "wikilink")
function.

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<string>` cdir := `**`CurrentDir`**`();`

*result: cdir = 'c:/data/dev/prj/tst/Operator/cfg*'