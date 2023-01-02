---
title: ASCII Files
permalink: /ASCII_Files/
---

ASCII files are often used as (exchange) formats for tabular data. The
[GeoDMS](/GeoDMS "wikilink") uses the gdal.vect
[StorageManager](/StorageManager "wikilink") to read and some
[GeoDMS](/GeoDMS "wikilink")
[StorageManagers](/StorageManager "wikilink") to read and write ASCII
files.

ASCII files are interpreted as [\|
UTF8](https://nl.wikipedia.org/wiki/UTF-8) encoded, functions to
translate [UTF8](https://nl.wikipedia.org/wiki/UTF-8) to other code
tables are being developed.

The following types of ASCII files are supported:

1.  [csv](/csv "wikilink"): (comma-separated values file)
2.  fixed length: files in which fields always start at the same
    position in a line and a line break as separator between records.
    Use the [xdb StorageManager](/xdb_StorageManager "wikilink") to
    read/write this kind of files.
3.  [xml](/xml "wikilink"): these files can be read with the [str
    StorageManager](/str_StorageManager "wikilink") and converted to
    meaningful arrays with the [parse_xml](/parse_xml "wikilink")
    function.