---
title: PC4 travel time matrix for Nederland van Boven
permalink: /PC4_travel_time_matrix_for_Nederland_van_Boven/
---

## introductie

Voor het [VPRO multimedia project: Nederland van
Boven](https://www.vpro.nl/programmas/nederland-van-boven.html#/mobility/0:63/0:255:0/0:255:0/@8/52.198/6.168?mode=auto&zip=1082),
hebben we een PC4
[herkomst-bestemmingsmatrix](/Origin_Destination_matrix_(trip_table) "wikilink")
berekend voor wegverkeer.

PC4 staat voor postcode 4, de eerste 4 cijfers van een postcode, waarvan
er in Nederland ruim 4.000 unieke van zijn. De PC4
[herkomst-bestemmingsmatrix](/Origin_Destination_matrix_(trip_table) "wikilink")
bevatten reistijden over de weg in minuten van ieder PC4 gebied naar
ieder PC4 gebied (ruim16 miljoen reistijden). De matrix is gebruikt in
de website van het VPRO project Nederland van Boven (2011) en in een
[deze analyse op
nu.nl](https://www.nu.nl/binnenland/2684618/bereikbaarheid-in-nederland.html?redirect=1).
Zie de sectie download voor de beschikbaarstelling.

## brondata

Twee belangrijke [open data](/Open_Data "wikilink") bronnen zijn
gebruikt voor het maken van de tabel:

-   OpenStreetMap (verder: [OSM](/OSM "wikilink")) en Nationaal Wegen
    Bestand (verder: [NWB](/NWB "wikilink")) voor de wegen
-   de Basisregistraties Adressen en Gebouwen (verder: de
    [BAG](/BAG "wikilink")) voor de herkomst/bestemmingslocaties

De volgende bewerkingen zijn uitgevoerd om de tabel te berekenen. Alle
bewerkingen zijn geconfigureerd in [GeoDMS](/GeoDMS "wikilink")
[configuratie bestanden](/Configuration_File "wikilink").

## selecties uit en aanvullingen op OSM

In 2011 is volledig gebruik gemaakt van
[OpenStreetMap(OSM)](/OSM "wikilink"). Voor de 2019 update is gekozen
voor het [Nationaal Wegen Bestand(NWB)](/NWB "wikilink"), daar dit voor
auto's tot een vollediger gesloten netwerk leidt.

Voor loopafstanden zouden we wel [OSM](/OSM "wikilink") aanraden, hierin
zijn ook belangrijke looppaden opgenomen.

Wegen uit België, Nordrhein-Westfalen en NiederSachsen, die van invloed
zijn op de reisafstanden tussen Nederlandse PC4 gebieden, hebben we
toegevoegd. Deze komen net als in 2011 uit [OSM](/OSM "wikilink").

Deze buitenlandse OSM wegen zijn verbonden met het NWB.

Het NL netwerk, gekoppeld met de buitenlande wegen, resulteerde in een
niet volledig verbonden netwerk. Zo ontbraken bootverbindingen naar
Waddeneilanden, waardoor deze eilanden subnetwerken vormden. Om dit
probleem op te lossen zijn:

-   handmatig bootverbindingen naar de Waddeneilanden in het netwerk
    opgenomen.
-   weggelaten niet verbonden subnetwerken, zoals ventwegen en losse
    wegsegmenten op industriegebieden.

Zowel in de [OSM](/OSM "wikilink") als in het [NWB](/NWB "wikilink") is
een typering van wegen beschikbaar. Op basis van deze typering is aan
een ieder wegsegment een indicatie van de snelheid gekoppeld.

Aan het netwerk zijn vervolgens de PC4 locaties gekoppeld, (zie kopje 4)
resulterend in een volledig verbonden netwerk.

## berekenen van de reistijd per wegsegment

De reistijden per netwerksegment worden bepaald door:

-   **de lengte van het segment**: deze worden door de
    [GeoDMS](/GeoDMS "wikilink") berekend.
-   **het type weg**: (snelweg, doorgaande weg, straat e.d.) uit
    [OSM](/OSM "wikilink")/[NWB](/NWB "wikilink"). Voor ieder wegtype is
    opgegeven wat de gemiddelde snelheid is op dit type weg.
-   **kruispunten**: het passeren van kruispunten kost tijd. Hiervoor
    word per kruispunt een extra term van een aantal seconden opgenomen,
    meer seconden naarmate op de kruispunten meer wegsegmenten uitkomen.

## bepaling locaties per PC4 gebied op basis van de BAG

Reistijden worden berekend van herkomstlocaties naar
bestemmingslocaties. Per PC4 gebied moet hiervoor 1 locatie gekozen
worden. Vaak wordt bijvoorbeeld gebruik gemaakt van het [geometrische
zwaartepunt](https://nl.wikipedia.org/wiki/Zwaartepunt) van het PC4
gebied.

Bij bereikbaarheidsanalyses gaat het om de bereikbaarheid van relevante
locaties zoals woningen. Daarom hebben we gekozen om voor iedere PC4 als
locatie het zwaartepunt van de [BAG](/BAG "wikilink") verblijfsobject
locaties te bepalen.

De verschillen tussen deze locaties en de geometrische zwaartepunten van
PC4 gebieden (op basis van het areaal) worden getoond in de volgende
figuur:

[<File:VerschilZwaartepuntAdresCentrum.png>](/File:VerschilZwaartepuntAdresCentrum.png "wikilink")

De grijze driehoekjes geven de locaties van de [geometrische
zwaartepunten](https://nl.wikipedia.org/wiki/Zwaartepunt) aan, de zwarte
rondjes de zwaartepunten van de gerelateerde verblijfsobjecten.

## berekenen van reistijden

Met de [dijkstra functies](/Dijkstra_functions "wikilink") van de
[GeoDMS](/GeoDMS "wikilink") zijn voor de reistijden berekend.

## downloads

-   De geüpdate matrix en tabel van 29 januari 2019 zijn
    [hier](https://www.geodms.nl/downloads/OD/PC4_PC4_reistijden_20190129.zip)
    beschikbaar onder
    [CC-SA-BY-NL-30](https://creativecommons.org/licenses/by-sa/3.0/nl/)
    voorwaarden. Het betreft een zip (88 MB) bestand met daarin twee
    .csv bestanden (matrix en tabelweergave).
-   De oorspronkelijke tabel van 6 december 2011 is
    [hier](https://www.geodms.nl/downloads/OD/od_14_09_2011.zip)
    beschikbaar onder
    [CC-SA-BY-NL-30](https://creativecommons.org/licenses/by-sa/3.0/nl/)
    voorwaarden. Het betreft een zip (55 MB) bestand met daarin een .dbf
    bestand.