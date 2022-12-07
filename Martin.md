---
title: Martin
permalink: /Martin/
---

__NOTOC__

`           unit`<uint32>` afstand :=`
`               dijkstra_m('bidirectional;startPoint(Node_rel);endPoint(Node_rel);cut(OrgZone_max_imp);od:impedance,OrgZone_rel,DstZone_rel'`
`                   , network/LinkSet/length_m`
`                   , network/F1`
`                   , network/F2`
`                   , network/nr_orgNode`
`                   , network/nr_destNode`
`                   , impcut_m`
`               )`
`           {`
`               attribute`<string>`  key          := string(OrgZone_rel) + '_' + string(DstZone_rel);`
`               attribute`<float32>` impedance_km := float32(round(impedance / 100f)) / 10f;`
`           }`

`           unit`<uint32>` reistijd_incl_afstand :=`
`               dijkstra_m('bidirectional;startPoint(Node_rel);endPoint(Node_rel);cut(OrgZone_max_imp);alternative(link_imp):alt_imp;od:impedance,OrgZone_rel,DstZone_rel'`
`                   , network/LinkSet/traveltime_s`
`                   , network/F1`
`                   , network/F2`
`                   , network/nr_orgNode`
`                   , network/nr_destNode`
`                   , impcut_s`
`                   , network/LinkSet/length_m`
`               )`
`           {`
`               attribute`<string>`  key           := string(OrgZone_rel) + '_' + string(DstZone_rel);`
`               attribute`<int32>`   impedance_min := round(impedance / 60f);`
`               attribute`<float32>` alt_imp_km    := float32(round(alt_imp / 100f)) / 10f;`
`               attribute`<afstand>` afstand_rel   := rlookup(key, afstand/key);`
`           }`

### Progress reports

## week 39 **(20 sep - 24 sep 2021)**

-   Kassa afstandsberekeningen
-   Clooblue meekijken met Jip
-   MG migratie Hoeksche Waard
-   Documentatie issues rondom GeoDMS Run
-   Vakantie (vanaf 23 sep)

## week 38 **(13 sep - 17 sep 2021)**

-   MG migratie Hoeksche Waard
-   Ondersteunen cursus Chris
-   PBL kwartaaloverleg
-   Begravenis
-   Update geschikte woningvoorraad voor InFact

## week 37 **(6 sep - 10 sep 2021)**

-   MG migratie Hoorn afronden
-   MG migratie Hoeksche Waard
-   Ondersteunen KPE
-   CoolBlue
-   Maken factuur pbl & Powerpoint

## week 35 **(30 aug - 3 sep 2021)**

-   MG migratie Hoorn
-   MG migratie Hoeksche Waard
-   offerte WoonZorgconcept bespreken
-   Ondersteunen KPE

## week 33 **(16 aug - 20 aug 2021)**

-   MG migratie Hoorn
-   MG migratie Hoeksche Waard
-   MG Waardenland prognose toevoegen
-   facturen
-   offerte WoonZorgconcept
-   Coolblue inplannen

## week 32 **(9 aug - 14 aug 2021)**

-   MG Leiden update, nieuwe data
-   KL Migratie
-   offerte Coolblue
-   bezoek aan Lansingerland
-   offerte WoonZorgconcept

## week 31 **(2 aug - 6 aug 2021)**

-   MG Leiden update, nieuwe data
-   Lansingeland migratie
-   KL Migratie
-   Overleg Coolblue
-   bezoek aan Mapifaction

## week 30 **(26 juli - 30 juli 2021)**

-   WZW Enschede klaarzetten
-   MG Nieuwegein huisartsen data
-   Waardenland prognoses verwerken
-   MG Leiden update
-   KL Migratie

## week 29 **(19 juli - 23 juli 2021)**

-   Waardenland prognoses verwerken
-   Brandveilig Wonen nieuwe data
-   MG Leiden update
-   MG Nieuwegein migratie
-   KL Migratie
-   Data voor EDM verwerken

## week 28 **(12 juli - 16 juli 2021)**

-   Brandveilig Wonen nieuwe data
-   MG Leiden update
-   MG Nieuwegein migratie
-   MG Den Haag migratie
-   Dagje Bart over MG5
-   Data voor EDM verwerken

## week 27 **(5 juli - 9 juli 2021)**

-   Waardenland afstandskaarten
-   Documentatie issues
-   MG Leiden update
-   MG Nieuwegein/GooiNH migratie
-   MG Den Haag migratie
-   Vragen Bas

## week 26 **(28 juni - 2 juli 2021)**

-   verwerken commentaar cursus
-   maken kansenkaart Nieuwegein
-   Kennemerland overleg
-   Presentatie Chris Jacobs (30 juni)
-   Bijeenkomst Open Source GIS (1 juli)
-   verder met Leiden update
-   update Nieuwegein/GooiNH

## week 25 **(21 juni - 25 juni 2021)**

-   PBL kwartaal overleg (22 juni) plus voorbereiden
-   PBL cursus Vesta (24 juni) plus voorbereiden
-   Geonovum, sessie met Paul en Bert
-   puntjes BAG 2.0
-   start met Leiden update

## week 24 **(14 juni - 18 juni 2021)**

-   PBL kwartaal overzicht : PowerPoint
-   Drechtsteden, data verwerken en kaartlagen configureren
-   aanpassingen cursus voor 24 juni
-   puntjes BAG 2.0 met Jip
-   vragen Bas
-   contact leggen over Leiden update

## week 23 **(7 juni - 12 juni 2021)**

-   PBL kwartaal overzicht : uren staten en PowerPoint
-   Drechtsteden, data verwerken en kaartlagen configureren
-   update Zuid Kennemerland Map Gallery
-   aanpassingen cursus
-   puntjes BAG 2.0 met Jip
-   vragen Bas

## week 22 **(31 mei - 4 juni 2021)**

-   WoonZorg NL update, deadline
-   verder werken met Drechtsteden
-   update Zuid Kennemerland Map Gallery
-   CBS gebruikersdag
-   aanpassingen cursus, commentaar Erik in .dms scripts
-   puntjes BAG 2.0 met Jip
-   vragen Bas

## week 21 **(25 - 28 mei 2021)**

-   afronden voorbereidingen cursus, commentaar Erik in .dms scripts
-   donderdag cursusdag
-   opleveren script Hans van Amsterdam
-   BrandVeilig wonen aanpassingen demografie lagen
-   verder werken met Drechtsteden
-   WoonZorg NL update afhankelijk data
-   update Zuid Kennemerland Map Gallery
-   puntjes BAG 2.0 met Jip
-   CBS testpanel
-   vragen Bas

## week 20 **(17 - 21 mei 2021)**

-   geodms academy, specifieke onderdelen voor Vesta
-   geodms academy, Module2: "Working with ...." -> "Loading and storing
    data sources"
-   begin maken Drechtsteden
-   Nieuwegein prognose demografie
-   WoonZorg NL update
-   vragen Bas

## week 19 **(10 - 12 mei 2021)**

-   WoonZorg NL update, aanpassingen aan kaartlagen
-   geodms academy, verbeteringen van Erik en verder aan module voor
    Vesta
-   vragen Bas
-   Nieuwegein prognose demografie
-   begin maken Drechtsteden

## week 18 **(3 - 7 mei 2021)**

-   Erik op weg helpen
-   WoonZorg NL update
-   geodms academy verder aan module voor Vesta
-   vragen Bas
-   Nieuwegein
-   begin maken Drechtsteden

## week 17 **(26 - 30 april 2021)**

-   WoonZorg NL update
-   geodms academy verder aan module voor Vesta
-   vragen Bas
-   Nieuwegein
-   EDM opleveren: BAG 2.0 van april verwerken en koppeling maken met
    BRK
-   GeoParaat, versie voorjaar 2021

## week 16 **(19 - 23 april 2021)**

-   WoonZorg NL update
-   geodms academy verder aan module 2
-   vragen over en 'opschonen' 2UP in overleg met Bas
-   verder werken aan Nieuwegein
-   EDM: BAG 2.0 van april verwerken en koppeling maken met BRK

## week 15 **(12 - 17 april 2021)**

-   WoonZorg NL update
-   presentatie 14 april over WoonZorgwijzer
-   geodms academy verder aan module 2
-   vragen over en 'opschonen' 2UP in overleg met Bas
-   kaarten maken voor Leiden
-   verder werken aan Nieuwegein
-   EDM: BAG 2.0 van april verwerken en koppeling maken met BRK

## week 14 **(6 - 9 april 2021)**

-   WoonZorg NL update
-   presentatie voorbereiden 14 april over WoonZorgwijzer
-   Scripts maken voor Hans van Amsterdam
-   informatie uit cursus verwerken, aanpassen aan geodms academy
-   vragen over en 'opschonen' 2UP in overleg met Bas
-   kaarten maken voor Waalwijk
-   opzet maken voor Nieuwegein
-   offerte schrijven voor Drechtsteden
-   afstandsberekeningen voor OV haltes voor leefbaarometer

## week 13 **(29-1 maart/april 2021)**

-   WoonZorg NL update
-   BAG 2.0 testen
-   presentatie voorbereiden 14 april over WoonZorgwijzer
-   Scripts maken voor Hans van Amsterdam
-   informatie uit cursus verwerken, aanpassen aan geodms academy
-   vragen over en 'opschonen' 2UP in overleg met Bas

## week 12 **(22-26 maart 2021)**

-   WoonZorg NL update
-   BAG 2.0 testen

<!-- -->

-   Scripts maken voor Hans van Amsterdam
-   informatie uit cursus verwerken, aanpassen aan geodms academy
-   vragen over en 'opschonen' 2UP in overleg met Bas

## week 11 **(15-19 maart 2021)**

-   WoonZorg NL update

<!-- -->

-   Scripts maken voor Hans van Amsterdam
-   informatie uit cursus verwerken, aanpassen aan geodms academy
-   vragen over en 'opschonen' 2UP in overleg met Bas -> documentatie
    max/min_elem, argmax/min, subset

## week 10 **(8-13 maart 2021)**

-   WoonZorg NL update
-   PBL bijeenkomst voorbereiden
-   Maken Offerte update Leiden
-   informatie uit cursus verwerken, aanpassen aan geodms academy
-   vragen over en 'opschonen' 2UP in overleg met Bas

## week 9 **(1-5 maart 2021)**

-   Analyses voor Leefbaarometer, toekennen van hitte en wateroverlast
    kaarten
-   WoonZorg NL update, data is ontvangen
-   BAG 2.0, issues met caching
-   informatie uit cursus verwerken, aanpassen aan geodms academy
-   vragen over en 'opschonen' 2UP in overleg met Bas

## week 8 **(22-26 februari 2021)**

-   Maken voorbeeld scripts Hans van Amsterdam
-   Analyses voor Leefbaarometer
-   WoonZorg NL update
-   BAG 2.0, issue met woonplaatsen en werken aan snapshot
-   informatie uit cursus verwerken, aanpassen aan geodms academy
-   vragen over en 'opschonen' 2UP in overleg met Bas

## week 7 **(15-20 februari 2021)**

-   WoonZorg NL update
-   BAG 2.0
-   informatie uit cursus verwerken, aanpassen aan geodms academy
-   mantis.objectvision.nl, rollen op viewer zetten
-   www.objectvision.info/geodms.nl
-   vragen over en 'opschonen' 2UP in overleg met Bas

## week **6 (8-13 februari 2021)**

-   ondersteunen bij cursus
-   WoonZorg NL update
-   Veiligheidsregio ZO bevolkingsgegevens
-   mantis.objectvision.nl, rollen op viewer zetten
-   afronden www.objectvision.info/geodms.nl
-   vragen over en 'opschonen' 2UP in overleg met Bas
-   BAG 2.0

## week **5 (1-5 februari 2021)**

-   GeoDMS testen
-   WoonZorg NL update, Veiligheidsregio ZO bevolkingsgegevens
-   mantis.objectvision.nl, rollen op viewer zetten
-   verder werken aan www.objectvision.info
-   vragen over en 'opschonen' 2UP in overleg met Bas
-   begin inventarisatie BAG 2.0

## week **4 (25-29 januari 2021)**

-   GeoDMS testen
-   BAG jan 2021 vewerken voor o.a.: WoonZorg NL, Veiligheidsregio ZO,
    EDM (bijna gereed), GeoParaat
-   mantis.objectvision.nl, rollen op viewer zetten
-   verder werken aan www.objectvision.info
-   vragen over en 'opschonen' 2UP in overleg met Bas

## week **3 (18-22 januari 2021)**

-   GeoDMS testen
-   BAG jan 2021 downloaden voor o.a.: WoonZorg NL, Veiligheidsregio ZO,
    EDM, GeoParaat
-   mantis.objectvision.nl, rollen op viewer zetten
-   Nieuwe wiki, buffering & poly2grid (verschillende gridniveaus)
-   gebruik maken van profiel Jip voor o.a. www.objectvision.nl
-   vragen over en 'opschonen' 2UP in overleg met Bas

## week **2 (11-15 januari 2021)**

-   GeoDMS testen 7301
-   [<https://www.geodms.nl/mantis> (vanaf
    issue 1351)](/Mantis "wikilink")
-   Nieuwe wiki
-   gebruik maken van profiel Jip voor o.a. www.objectvision.nl
-   vragen over en 'opschonen' 2UP in overleg met Bas

## week **1 (4-8 januari 2021)**

-   GeoDMS testen 7240
-   [<https://www.geodms.nl/mantis>](/Mantis "wikilink")
-   Nieuwe wiki
-   begin maken www.objectvision.nl
-   vragen over en 'opschonen' 2UP in overleg met Bas

## week **51 (14-18 december 2020)**

-   GeoDMS testen 7239
-   Schiedam: Aanpassingen Woonvisie
-   Nieuwe wiki
-   Haarlem: Update WoonZorg voorzieningen
-   [<https://www.geodms.nl/mantis>](/Mantis "wikilink") installeren
-   'opschonen' 2UP in overleg met Bas

## week **50 (7-11 december 2020)**

-   GeoDMS testen 7239
-   Presentatie 4e kwartaal voor PBL
-   Schiedam: Demografie Prognose kaartlagen
-   Nieuwe wiki
-   'opschonen' 2UP in overleg met Bas

## week **49 (30-4 december 2020)**

-   GeoDMS testing 7239
-   Leiden: Speelplekken in viewer
-   Schiedam: Demografie kaartlagen
-   Nieuwe wiki
-   Administratie, factuur maken Leiden
-   'opschonen' 2UP in overleg met Bas

## week **48 (23-29 november 2020)**

-   GeoDMS testing 7238
-   Kennemerland: Updaten WoonZorg locaties
-   Schiedam: Demografie kaartlagen
-   Nieuwe wiki
-   Administratie, factuur maken
-   Beginnen aan 'opschonen' 2UP