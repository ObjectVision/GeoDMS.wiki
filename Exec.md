---
title: Exec
permalink: /Exec/
---

''[File, Folder and Read
functions](/File,_Folder_and_Read_functions "wikilink") exec(ute)

## syntax

-   exec(*command*)

## definition

exec(*command*) **executes** the *command*
[argument](/argument "wikilink").

if the results of the exec command (for instance a list of files to be
imported) are used further in the process, use the [Exec
ec](/Exec_ec "wikilink") function to make sure the command is executed
or an error code is generated.

## applies to

-   *command* with string [value type](/value_type "wikilink")

## since version

5.15

## example

[`container`](/container "wikilink")` calc := `**`exec`**`('calc.exe');`

## see also

-   [exec ec](/exec_ec "wikilink")
-   [execDll](/execDll "wikilink")