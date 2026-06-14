## AHN

Het [Actueel Hoogtebestand Nederland (AHN)](https://www.ahn.nl) is de
digitale hoogtekaart voor heel Nederland. Het bevat gedetailleerde en
precieze hoogtegegevens.

Sinds maart 2014 is het AHN beschikbaar als [[Open Data]].

## download

-   <https://www.pdok.nl/nl/producten/pdok-downloads/atomfeeds>
-   <https://www.pdok.nl/nl/ahn3-downloads>

De AHN2/3 griddata worden beschikbaar gesteld in een zip formaat met
daarin ongecomprimeerde tiffs in een 4 bytes precisie. Wij hebben de
data omgezet naar tiff data met compressie in een cm precisie (2 bytes).
Daarmee gaat **geen** informatie verloren maar wordt de omvang van de
tiffs wel een factor 5 kleiner. Hiermee kunnen veel toepassingen
substantieel sneller uitgevoerd worden. Neem gerust contact met ons op
voor het gebruik van deze data.

## inlezen en aggregeren (performance)

De AHN-bladen worden geleverd als *gestripete* GeoTiffs (`Block=10000x1`). Sinds
GeoDMS 20.1.0 kun je deze snel inlezen en aggregeren zónder eerst te hertegelen,
door het grid-domain door de TIFF te laten bepalen. Zie
[[GeoDMS Default Tiling]] voor de werkwijze en een uitgewerkt
resample-voorbeeld (0.5 m → 50 m), en [issue #1098](https://github.com/ObjectVision/GeoDMS/issues/1098).

## toepassingen

De AHN data wordt gebruiken we om:

-   pandhoogtes te bepalen van BAG panden en daarmee
    het aantal verdiepingen te schatten.
-   de steilheid van wegen te bepalen, zie [voorbeeld in
    Gronsveld](http://maps.objectvision.nl/martin/?layers=OPENBASISKAART,MARGRATEN_GLOOING_WEGSEGMENT_50CM,&zoom=12&lat=313340.1&lon=179191.76&language=nl).
    Voor doelgroepen met mobiliteitsbeperkingen kunnen wegsegmenten met
    meer dan 3% stijging al barrieres vormen.
-   Het maken van reliëfkaarten zowel op
    [gebied](http://maps.objectvision.nl/martin/?layers=OPENBASISKAART,MARGRATEN_HILLSHADE,&zoom=9&lat=314689.56&lon=183043.74&language=nl)
    als op
    [straatniveau](http://maps.objectvision.nl/martin/?layers=OPENBASISKAART,MARGRATEN_HILLSHADE,&zoom=12&lat=314553.9&lon=186206.7&language=nl).