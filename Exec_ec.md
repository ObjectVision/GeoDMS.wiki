---
title: Exec ec
permalink: /Exec_ec/
---

''[File, Folder and Read
functions](/File,_Folder_and_Read_functions "wikilink")
exec(ute)_ec(errorcode)

## syntax

-   exec_ec(*command*)

## definition

exec_ec(*command*) **executes** the *command*
[argument](/argument "wikilink") returns its ExitCode,

This enables a modeller to use that result in for example the
construction of a storage name of a source that can only be read after
completion of that process.

## applies to

-   *command* with string [value type](/value_type "wikilink")

## since version

7.314

## example

This example shows how to use the *exec_ec* function to make a list of
files in a folder and store the resulting list in a text file, that can
be used later in the process to read all files from the folder.

The CanGenerate parameter can be used in your expression to process all
files, making sure the list of files or an error code is generated
first.

`container folderinfo`
`{`
`  container impl`
`  {`
`     `[`parameter`](/parameter "wikilink")<string>` FileNameDirInfo := '%LocalDataProjDir%/dirinfo_' + date +'.str';`
`     `[`parameter`](/parameter "wikilink")<string>` DirCmdOrg       := `[`Expand`](/Expand "wikilink")`(., 'Dir '+ XmlDir +'/*.xml > ' + FileNameDirInfo);`
`     `[`parameter`](/parameter "wikilink")<string>` DirCmd          := `[`Replace`](/Replace "wikilink")`(DirCmdOrg, '/', '\\') + ' /B';`
`   }`

`   `[`parameter`](/parameter "wikilink")<uint32>`   writeFileList   := exec_ec(Expand(., '%env:ComSpec%'), '/c ' + impl/DirCmd, Expand(., '%LocalDataProjDir%'));`
`   `[`parameter`](/parameter "wikilink")<bool>`     CanGenerate     := writeObjectenlijst == 0 `
`}`

## see also

-   [exec](/exec "wikilink")
-   [execDll](/execDll "wikilink")