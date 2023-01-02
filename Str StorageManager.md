---
title: Str StorageManager
permalink: /Str_StorageManager/
---

The values of a string data item can be read from and written to a (set
of) ASCII file(s) with the str/strfiles
[StorageManager](/StorageManager "wikilink").

-   The str [StorageManager](/StorageManager "wikilink") is used to read
    parameters values from and write parameters values to a single ASCII
    file.
-   The strfiles [StorageManager](/StorageManager "wikilink") is used to
    read attributes from and write attributes to a set of ASCII files.

## str

Example:

[`parameter`](/parameter "wikilink")<string>` StringParam`
`:  StorageName = "%projDir%/data/file01.txt"`
`,  StorageType = "str";`

In this example the data for the parameter StringParam is read from the
file file01.txt. Both [StorageName](/StorageName "wikilink") and
[StorageType](/StorageType "wikilink") properties need to be configured
for this parameter:

-   The [StorageName](/StorageName "wikilink") property needs to refer
    to the filename from which the data is read and or written to.
-   The [StorageType](/StorageType "wikilink") property needs to be
    configured to str.

This [StorageManager](/StorageManager "wikilink") is also used in the
[TableChopper](/TableChopper_(read_ascii_file) "wikilink")/[TableComposer](/TableComposer_(write_ascii_file) "wikilink")
to read/write csv files and in combination withe the
[parse_xml](/parse_xml "wikilink") function to read xml files.

## strfiles

Example:

[`unit`](/unit "wikilink")<uint32>` FileSet: nrofrows = 5`
`{     `
`   `[`attribute`](/attribute "wikilink")<string>` StringAtt`
`   :  `[`StorageName`](/StorageName "wikilink")` = "%projDir%/data/StrFiles" `
`   ,  `[`StorageType`](/StorageType "wikilink")` = "strfiles";`
`   `[`attribute`](/attribute "wikilink")<string>` FileName:`
`      ['file01.kml','file02.kml','file03.kml','file04.kml','file05.kml'];`
`}`

In this example the data for the five elements of
[attribute](/attribute "wikilink") StringAtt is read from the text
files: file01.kml .. file05.kml. Both
[StorageName](/StorageName "wikilink") and
[StorageType](/StorageType "wikilink") properties need to be configured
for the attribute:

-   The [StorageName](/StorageName "wikilink") property needs to refer
    to the foldername in which the files occur, from which the data is
    read (and or written to).
-   The [StorageType](/StorageType "wikilink") property needs to be
    configured to strfiles.
-   A string [attribute](/attribute "wikilink") with the name FileName
    needs to be configured in the same container. This
    [attribute](/attribute "wikilink") needs to contain the names of the
    files from which the data is read and/or written to. In this example
    the file names are read from the configuration file with the \[\]
    syntax.