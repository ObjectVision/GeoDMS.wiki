---
title: ExecDll
permalink: /ExecDll/
---

*[File, Folder and Read
functions](/File,_Folder_and_Read_functions "wikilink") exec(ute)Dll*

## syntax

-   execDll(*dll*, *function*)

## definition

execDll(*dll*, *function*) **executes the *function* in the *dll***.

## applies to

-   dll and function with string [value type](/value_type "wikilink")

## since version

5.15

## example

[`container`](/container "wikilink")` execDll := `**`execDll`**`('C:/dev/bin/accessrun.dll','RunProcAndWait');`

## see also

-   [exec](/exec "wikilink")