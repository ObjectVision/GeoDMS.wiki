---
title: MakeSnapshot
permalink: /MakeSnapshot/
---

*[BAG Toolkit](/BAG_Toolkit_1.1 "wikilink") MakeSnapshot*

## introduction

If you have your
[BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") data
available in [FSS](/FSS "wikilink") format (see
[Xml2FSS](/Xml2FSS "wikilink")) you can make snapshots for mutiple
snapshot dates.

A snapshot is defined as a state of the
[BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") at a
specific date, in which the identifiers of each
[BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") object
can be used as primary keys for these BAG object entities.

A snapshot can also be made for a specific geographic extent and a
selection of states per
[BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") object
type.

## selection

To select the state of the
[BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") at a
specfic date, we use the following three selection criteria:

-   The snapshot date must be **the same or later than the BEGINDATUM**
    field of each BAG object
-   The snapshot date must be **before the EINDDATUM** of each BAG
    object field or the EINDDATUM field is empty.
-   Only objects are selected for which the field **IS_INACTIEF is
    false.**

Due to errors in the
[BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") the
identifiers in the resulting entities of this selection process are
still not always unique. Therefore we use a [unique](/unique "wikilink")
operation (group by) on these identifiers to force this condition.

## derived entities and attributes

In a full snapshot the following additional information is calculated
and added to the snapshot result:

1.  **woonpand_type**: This uint8 [attribute](/attribute "wikilink") is
    added for each pand in the
    [BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink").
    Based on the geometry of neighboring panden and the number of
    verblijfsobjecten in the pand, a typology is derived for the type of
    pand, see
    [example](http://maps.objectvision.nl/gallery/?layers=BRT,PANDTYPERING_OBJECTVISION_PAND_TYPE,&zoom=12&lat=455152.3&lon=138916.52&language=nl).
    Select item:
    *snapshot_date/afleidingen/panden/geometrie/woonpand_type* >
    TableView for the labels of the occurring types.
2.  **adres**: a new table, based on the nummeraanduidingen with all
    address fields and a point geometry for each address. These
    geometries are mainly derived from the verblijfsobject point
    geometries, for ligplaatsen/standplaatsen and verblijfsobjecten with
    polygon geometries, the centroid is used.

Optional, if the height information [parameter](/parameter "wikilink")
is set to True (see [How to use the
script](/How_to_use_the_BAG_Snapshot_script "wikilink")), three
additional [attributes](/attribute "wikilink") are added for each pand
in the [BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink"):

1.  AHN_hoogte: an uint16 [attribute](/attribute "wikilink") with the
    height of the pand in cm, based on the 70th percentile of all AHN
    observations in the pand polygon.
2.  AHN_inwinjaar: an uint16 [attribute](/attribute "wikilink") with the
    year the used AHN observations for the pand were collected. For
    panden with a bouwjaar later than the the inwinjaar, we advice not
    to use the AHN_hoogte.
3.  obvAHN3: a boolean [attribute](/attribute "wikilink") indicating if
    the data from the AHN3 (True) or the AHN2 (False) is used.

## how to use the script

-   [How to use the
    script](/How_to_use_the_BAG_Snapshot_script "wikilink")

## requirements/licensing/download

-   See [BAG Toolkit](/BAG_Toolkit_1.1 "wikilink")

## troubleshooting

If updating item: MaakVolledigeSnapshot or MaakAdressenTabe results in
an error, check if:

1.  your %SourceDataDir%/BAG/date/FSS folder contains FSS folders for
    each BAG object type (don't forget step 6 of the
    [Xml2FSS](/Xml2FSS "wikilink") process).
2.  your %SourceDataDir%/PHN folder contains a PHN_20210101.fss folder
    with 7 files, see also [requirements](/BAG_Toolkit_1.1 "wikilink").

After solving, ignore the error(s) and reload the configuration file.

## result

Based on the chosen item, you will get a full snapshot of all
[BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") object
types with additional [attributes](/attribute "wikilink")/entities or
only an address table for a specific date and optionally extent and
states.

Both date and extent become subfoldernames of the resulting FSS files.
The address table can be used for geocoding, The full snapshot can also
be used for many applications that need a snapshot of the
[BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink").

In the resulting snapshot folder als meta information is stored in a
file called: *overzicht.txt*.

This file describes the number of objects selected for each
[BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") object
type and some possible errors/strange values.