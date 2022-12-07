---
title: BAG Toolkit 1.1
permalink: /BAG_Toolkit_1.1/
---

*[Tools/Downloads](/Tools_and_Downloads "wikilink") BAG Toolkit 1.1*

## introduction

The [BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink")
Toolkit is used to model with the
[BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink").

The [BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") is a
rich dataset wich can be used in many applications, but its exchange
format (xml) is not very convenient for calculations and selections.

With the [BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink")
Toolkit you can make the data available in a suitable format for
modelling, calculate snapshots, derive entities/attributes and use the
[BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") adresses
for geocoding.

## components

The BAG Toolkit consists of three tools:

1.  [Xml2FSS](/Xml2FSS "wikilink") -> To make the
    [BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink")
    available in a format suitable for modelling.
2.  [MakeSnapshot](/MakeSnapshot "wikilink") -> To make a snapshot of
    the [BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink")
    at a specific date and optional for a geographic extent/state
    selection and calculate (optional) derived entities and attributes.
3.  [GeoCode](/GeoCode "wikilink") -> To geocode addresses with meta
    information on how the results are derived. This tool we developed
    with the [Spinlab department of the VU](https://spinlab.vu.nl/).

## requirements

-   [GeoDMS](/GeoDMS "wikilink") version 7.182 or later, see
    [Setup](/GeoDms_Setups "wikilink")
-   Internal ram: 16 Gb or more (as the
    [BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") is a
    very large dataset)
-   Hard disk space: 10 Gbyte or more
-   Access rights to your LocalDataDir (C:\\LocalData) and SourceDataDir
    (default C:\\SourceData). If not adjust these
    [placeholders](/Folders_and_Placeholders "wikilink") with the
    [GeoDMS GUI](/GeoDMS_GUI "wikilink") > Tools > Options.
-   For height information in snapshot, download the
    [PHN](https://www.geodms.nl/downloads/PHN/PHN_20210101.fss.zip) and
    unzip it in your %SourceDataDir%/PHN folder, see also [Folders and
    Placeholders](/Folders_and_Placeholders "wikilink")

## license

The BAG Toolkit is available under [GNU-GPL version 3
license](http://www.gnu.org/licenses/gpl-3.0.html)

## download

The Bag Toolkit scrips can be downloaded
[here](https://www.geodms.nl/downloads/BAG/bag_toolkit_v11_20190711.zip).
Extract the files from the .zip file in your self made [project
folder](/Folders_and_Placeholders "wikilink") (e.g D:/prj/BAG_toolkit)

## see also

Since 2020, the scripts and resulting
[BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") snapshots
in [geopackage format](https://en.wikipedia.org/wiki/GeoPackage) are
also available via [geoparaat](http://geoparaat.baasgeo.com)