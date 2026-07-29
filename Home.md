GeoDMS is an open-source platform for building large, fast and transparent spatial models. It combines a declarative modelling language, a high-performance calculation engine and an interactive map-and-table viewer, and it has been the engine behind national and European policy models since the late 1990s.

## Project wikis
Models built with GeoDMS, with their own documentation:
* [RSopen](https://github.com/ObjectVision/RSopen/wiki) — Spatial allocation model (PBL)
* [CRISP](https://github.com/ObjectVision/CRISP/wiki) - Cities and Rural Integrated Spatial Projections (EU-JRC)
* [NetworkModel PBL](https://github.com/ObjectVision/NetworkModel_PBL/wiki) — Accessibility-/networkmodel Netherlands (PBL)
* [NetworkModel EU](https://github.com/ObjectVision/NetworkModel_EU/wiki) - Accessiblity-/networkmodel Europe (EU-JRC)
* [Pand Hoogte Nederland](https://github.com/ObjectVision/PandHoogteNederland/wiki) - Determine building height from AHN and add to BAG
* [BAG-Tools](https://github.com/ObjectVision/BAG-Tools/wiki) - BAG-toolkit

![image](https://github.com/user-attachments/assets/bb7a96df-d70a-47fc-8e67-6365dc538676)

## Why GeoDMS?

A GeoDMS model is not a script that you run. It is a specification of results: every map, table and indicator is declared as an expression over source data and other results, and the engine determines how, when and in what order to calculate. That one design choice is what makes GeoDMS models fast, reproducible and auditable:

- Built for scale: GeoDMS calculates interactively with country- to continent-sized grids, such as the Netherlands at 10 meter or Europe at 100 meter resolution (hundreds of millions of cells), on an ordinary Windows machine. Automatic [[tiling|GeoDMS Default Tiling]] processes grids segment by segment, so models work with far more data than fits in memory.
- Calculate only what is needed: all results form a dependency tree that the engine evaluates lazily. Only the items you actually request are calculated, and within a session nothing is computed twice. Stable intermediates can be [[decoupled|Strategic decoupling]] to disk, declared in the configuration itself, so iterating on the part of the model you are working on takes minutes, not hours.
- Transparent to the core: every result can be traced in the [[GUI|User Guide GeoDMS GUI]] through its [[expression]] down to the source data. Configurations are plain text files that can be versioned, diffed and reviewed in git. No black boxes, no undocumented run orders.
- Fewer silent errors: data items carry [[units|Unit]] with a metric, and the engine checks their consistency: meters cannot be added to seconds, and euros per m2 multiplied by m2 yields euros. Whole classes of mistakes that pass silently in a script fail at configuration time in GeoDMS.
- See everything, instantly: any intermediate result can be shown as a map or table with one click, without writing export or plotting code. Reviewing a model means browsing it.
- Scenarios side by side: model variants are configured as substitutions on a shared tree, so alternatives can be calculated and compared while everything they have in common is computed only once.

The page [[Why GeoDMS]] makes this case in more detail.

## Coming from Python?

Most modellers who consider GeoDMS already know Python, and the real question is not which language is finer but where the model itself should live. Our advice, after 25 years of national-scale models: build the model in GeoDMS and use Python around it, not the other way around. The model core is where correctness, speed and traceability are earned, and that is exactly what the engine provides: units checked, dependencies managed, every result inspectable. An external script in the middle of a calculation chain is a black box to the engine; it breaks the dependency tree and the audit trail for everything downstream (see [[Expression]]). At the edges, Python shines: estimating parameters, machine learning, figures and reports. [[GeoDMS through Python]] describes three supported ways to connect the two, from driving the engine out of Python to embedding it via the [[Python bindings|Python-bindings]]. And the language barrier is lower than it looks: for pandas users the concepts map one to one, see the [translation table](Why-GeoDMS#for-pandas-and-numpy-users).

## Getting started

1. Download the latest [release](https://github.com/ObjectVision/GeoDMS/releases) and follow the [[Installation Instructions]].
2. Learn hands-on with the tutorials of the [GeoDMS Academy](https://github.com/ObjectVision/GeoDMS_Academy/wiki).
3. Explore the [[Configuration examples]] and the [[User Guide|User-Guide]].
4. Go deeper with [[How To Model|How-To-Model]] and the reference of [[operators and functions|Operators and functions]].

## Applications

The GeoDMS is a software framework for (spatial) modelling, used for:

- [Land Use modelling](https://github.com/ObjectVision/LandUseModelling/wiki)
- [Accessibility modelling](https://github.com/ObjectVision/AccessibilityModelling/wiki)
- [Energy modelling](https://www.pbl.nl/modellen/vesta)
- [Visualisation and projection of target groups](https://woonzorgwijzer.nl)

Tools to process the BAG (the Dutch register of buildings and addresses) can be downloaded and are documented in the [BAG-Tools wiki](https://github.com/ObjectVision/BAG-Tools/wiki).

## Users

The GeoDMS is extensively used in policy applications; some major users/applications are:
- **Planbureau voor de Leefomgeving (Netherlands Environmental Assessment Agency)**
  - _Land-use modelling_
    - [Stresstest kwetsbare gebieden, 2026](https://www.pbl.nl/publicaties/stresstest-kwetsbare-gebieden)
    - [RuimteScanner 2.0: Systeembeschrijving, 2024](https://doi.org/10.13140/RG.2.2.30442.29129) 
    - [Planmonitor NOVI, 2023](https://www.pbl.nl/publicaties/planmonitor-novi-2023)
    - [Ruimtelijke Verkenningen, 2023](https://www.pbl.nl/publicaties/vier-scenarios-voor-de-inrichting-van-nederland-in-2050)
    - [Actualisatie landgebruik Deltascenario's, 2023](https://research.vu.nl/en/publications/actualisering-landgebruik-deltascenarios-2023)
    - [Grote opgaven in een beperkte ruimte, 2021](https://www.pbl.nl/publicaties/grote-opgaven-in-een-beperkte-ruimte)
    - [Actualisatie landgebruik Deltascenario's, 2017](https://research.vu.nl/en/publications/actualisering-landgebruiksimulatie-deltascenarios-achtergronddocu)
  - _Accessibility modelling_
    - [Beter bereikbaar?, 2024](https://www.pbl.nl/publicaties/beter-bereikbaar)
    - [Toegang voor iedereen?, 2022](https://www.pbl.nl/publicaties/toegang-voor-iedereen)
  - _Energy modelling_
    - [Actualisatie startanalyse aardgasvrije buurten, 2025](https://www.pbl.nl/publicaties/actualisatie-startanalyse-aardgasvrije-buurten-2025)
    - [Startanalyse aardgasvrije buurten, 2020](https://www.pbl.nl/publicaties/startanalyse-aardgasvrije-buurten-2020)
    - [Hestia](https://www.pbl.nl/publicaties/functioneel-ontwerp-hestia-10)
  - _Population modelling_
    - [2UP](https://www.pbl.nl/modellen/2up-towards-an-urban-preview)
- **Joint Research Centre for the European Commission**
  - _Land-use modelling_
    - [LUISA](https://data.jrc.ec.europa.eu/collection/luisa)
    - [LUISA-BEES](https://publications.jrc.ec.europa.eu/repository/handle/JRC123172)
  - _Population modelling_
    - [Introducing the CRISP model to downscale future population projections](https://research.vu.nl/en/publications/introducing-the-crisp-model-to-downscale-future-population-projec/)
    - [IGOR](https://github.com/ObjectVision/IGOR)
  - _Accessibility modelling_
    - African corridors
    - [European network model](https://github.com/ObjectVision/NetworkModel_EU)
    - [World wide network model to develop functional urban/rural areas](https://github.com/ObjectVision/NetworkModel_World)
- **Deltares**
- **TNO**
- **Bundesamt für Bauwesen und Raumordnung (Federal Office for Building and Regional Planning)**
  - [Land Use Scanner Germany](https://github.com/ObjectVision/LandUseScanner_Germany)
- **Provincie Noord-Holland**
  - [Richtingen & Ambities Noord-Holland: Keuzen in Kaart, 2025](https://hdl.handle.net/1871.1/a3aa6205-c755-435e-ac2d-172ee3e86d7e)
- **[WoonZorgWijzer applications](https://woonzorgwijzer.nl/)**
  - **Provincies**: [Zuid-Holland](https://zh.woonzorgwijzer.nl/app/map/1), [Noord-Holland](https://nh.woonzorgwijzer.nl/app/map/1), [Noord-Brabant](https://nb.woonzorgwijzer.nl/app/map/1), [Gelderland](https://ge.woonzorgwijzer.nl/app/map/1)
  - **Gemeenten**: [Hengelo](https://lokaal.woonzorgwijzer.nl/app/map/164), [Nieuwegein](https://lokaal.woonzorgwijzer.nl/app/map/356), [Hoorn](https://hoorn.wzwkaart.nl/app/map/1), [Lansingerland](https://ll.wzwkaart.nl/app/map/1), [Leiden](https://leiden.wzwkaart.nl/app/map/1), [Schiedam](https://schiedam.wzwkaart.nl/app/map/1)
  - **Regios**: [Breda en omstreken](https://bredaeo.wzwkaart.nl/app/map/1), [Hart van Brabant](https://hvb.wzwkaart.nl/app/map/1), [Midden-Holland](https://middenholland.wzwkaart.nl/app/map/1), [Gooi- en Vechtstreek](https://gooinh.wzwkaart.nl/app/map/1), [Rotterdam, Capelle en Krimpen ad IJssel](https://rck.wzwkaart.nl/app/map/1), [Waardenland](https://waardenland.wzwkaart.nl/app/map/1), [Zuid-Kennemerland & IJmond](https://kl.wzwkaart.nl/app/map/1)
