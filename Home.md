GeoDMS is an open-source platform for building large, fast and transparent spatial models. It combines a declarative modelling language, a high-performance calculation engine and an interactive map-and-table viewer, and it has been the engine behind national and European policy models since the late 1990s.

## Project wikis
Models built with GeoDMS, with their own documentation:
* [RSopen](https://github.com/ObjectVision/RSopen/wiki): Spatial allocation model (PBL)
* [CRISP](https://github.com/ObjectVision/CRISP/wiki): Cities and Rural Integrated Spatial Projections (EU-JRC)
* [NetworkModel PBL](https://github.com/ObjectVision/NetworkModel_PBL/wiki): Accessibility-/networkmodel Netherlands (PBL)
* [NetworkModel EU](https://github.com/ObjectVision/NetworkModel_EU/wiki): Accessiblity-/networkmodel Europe (EU-JRC)
* [Land Use modelling](https://github.com/ObjectVision/LandUseModelling/wiki): the methods behind the land-use models
* [Accessibility modelling](https://github.com/ObjectVision/AccessibilityModelling/wiki): the methods behind the network models
* [Pand Hoogte Nederland](https://github.com/ObjectVision/PandHoogteNederland/wiki): Determine building height from AHN and add to BAG
* [BAG-Tools](https://github.com/ObjectVision/BAG-Tools/wiki): BAG-toolkit

![image](https://github.com/user-attachments/assets/bb7a96df-d70a-47fc-8e67-6365dc538676)

## Why GeoDMS?

A GeoDMS model is not a script that you run. It is a specification of results: every map, table and indicator is declared as an expression over source data and other results, and the engine determines how, when and in what order to calculate. That one design choice is what makes GeoDMS models fast, reproducible and auditable:

- Built for scale: GeoDMS calculates interactively with country- to continent-sized grids, such as the Netherlands at 10 meter or Europe at 100 meter resolution (hundreds of millions of cells), on an ordinary Windows machine. Automatic [[tiling|GeoDMS Default Tiling]] processes grids segment by segment, so models work with far more data than fits in memory.
- Calculate only what is needed: all results form a dependency tree that the engine evaluates lazily. Only the items you actually request are calculated, and a calculation that several results have in common is shared by them (see [[calculation cache]]). Stable intermediates can be [[decoupled|Strategic decoupling]] to disk, declared in the configuration itself, so iterating on the part of the model you are working on takes minutes, not hours.
- Transparent to the core: every result can be traced in the [[GUI|User Guide GeoDMS GUI]] through its [[expression]] down to the source data. Configurations are plain text files that can be versioned, diffed and reviewed in git. No black boxes, no undocumented run orders.
- Fewer silent errors: data items carry [[units|Unit]] with a metric, and the engine checks their consistency: meters cannot be added to seconds, and euros per m2 multiplied by m2 yields euros. Whole classes of mistakes that pass silently in a script fail at configuration time in GeoDMS.
- See everything, instantly: any intermediate result can be shown as a map or table with one click, without writing export or plotting code. Reviewing a model means browsing it.
- Scenarios side by side: model variants are configured as substitutions on a shared tree, so alternatives can be calculated and compared while sharing the calculations they have in common.

The page [[Why GeoDMS]] makes this case in more detail.

## Coming from Python?

Most modellers who consider GeoDMS already know Python, and the real question is not which language is finer but where the model itself should live. Our advice, after 25 years of national-scale models: build the model in GeoDMS and use Python around it, not the other way around. The model core is where correctness, speed and traceability are earned, and that is exactly what the engine provides: units checked, dependencies managed, every result inspectable. An external script in the middle of a calculation chain is a black box to the engine; it breaks the dependency tree and the audit trail for everything downstream (see [[Expression]]). At the edges, Python shines: estimating parameters, machine learning, figures and reports. [[GeoDMS through Python]] describes three supported ways to connect the two, from driving the engine out of Python to embedding it via the [[Python bindings|Python-bindings]]. And the language barrier is lower than it looks: for pandas users the concepts map one to one, see the [translation table](Why-GeoDMS#for-pandas-and-numpy-users).

## Getting started

1. Download the latest [release](https://github.com/ObjectVision/GeoDMS/releases) and follow the [[Installation Instructions]].
2. Learn hands-on with the tutorials of the [GeoDMS Academy](https://github.com/ObjectVision/GeoDMS_Academy/wiki).
3. Explore the [[Configuration examples]] and the [[User Guide|User-Guide]].
4. Go deeper with [[How To Model|How-To-Model]] and the reference of [[operators and functions|Operators and functions]].

Use the [[AI skills|GeoDMS-AI-skills]] with Codex or Claude Code for polygon simplification and grid2poly, discrete land-use allocation, and travel-time, distance and timetable calculations.

## Who uses it

GeoDMS is the engine behind models that national and European policy leans on: the RuimteScanner and Vesta at PBL, LUISA and CRISP at the Joint Research Centre, the spatial projections in the United Nations' World Urbanization Prospects 2025, and the WoonZorgWijzer used by Dutch provinces and municipalities.

Who commissioned what, per client and with the year, is on [objectvision.nl/projects](https://www.objectvision.nl/projects/), and the reports and dissertations that came out of it on [objectvision.nl/publications](https://www.objectvision.nl/publications/).
