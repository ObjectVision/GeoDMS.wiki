---
title: File, Folder and Read functions
permalink: /File,_Folder_and_Read_functions/
---

File, Folder and Read [functions](/Operators_and_functions "wikilink")
operate on files and folders, like [MakeDir](/MakeDir "wikilink") or
[storage_name](/storage_name "wikilink") or read data in specific
formats, like [ReadLines](/ReadLines "wikilink")

-   [ExistingFile](/ExistingFile "wikilink") - *full path name of the
    filename argument if the file exists and in the alternative argument
    if the file does not exists*
-   [CreateFile](/CreateFile "wikilink") - *copies the*source
    filename*to the*target filename''
-   [InitFile](/InitFile "wikilink") - *copies the init filename to the
    target filename, synonym for CreateFile*
-   [CopyFile](/CopyFile "wikilink") - *copies the source filename to
    the target filename*

<!-- -->

-   [CurrentDir](/CurrentDir "wikilink") - *the folder of the root file
    of the loaded configuration*
-   [MakeDir](/MakeDir "wikilink") - *creates a new folder*
-   [fullPathName](/fullPathName "wikilink") - *full path name of the
    folder_or_filename argument*

<!-- -->

-   [exec](/exec "wikilink") - *executes a command argument*
-   [exec_ec](/exec_ec "wikilink") - *executes a command with a
    returning exitcode*
-   [execDll](/execDll "wikilink") - *executes a function in the dll*

<!-- -->

-   [storage_name](/storage_name "wikilink") - *value of the StorageName
    property*

<!-- -->

-   [ReadValue](/ReadValue "wikilink") - *a single parameter value from
    a string dataitem*
-   [ReadArray](/ReadArray "wikilink") - *an attribute, with row(s) of
    values from a string dataitem*
-   [ReadLines](/ReadLines "wikilink") - *an attribute with the
    concatenation of the values of the rows*
-   [ReadElems](/ReadElems "wikilink") - *an attribute, with column(s)
    of values from a string dataitem*

<!-- -->

-   [parse_xml](/parse_xml "wikilink") - *parses the contents of the
    argument with XML data into a set of configured attributes, based on
    the xml_scheme argument.*