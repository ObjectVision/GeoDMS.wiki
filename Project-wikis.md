This page lists the other GeoDMS wikis, of the Academy, the methods, the models, the tools and the tests, with their key pages.

Much of the documentation that shows what GeoDMS is used for is in those wikis, not in this one. The wikis of the GeoDMS Academy, RSopen, NetworkModel PBL and CRISP are also published on [geodms.nl](https://www.geodms.nl), and on that site the links to them lead to those copies.

The clients and projects behind these models are listed on [objectvision.nl/projects](https://www.objectvision.nl/projects/).

## Learning GeoDMS

* The [GeoDMS Academy](https://github.com/ObjectVision/GeoDMS_Academy/wiki) teaches the language step by step, from installation to land-use allocation and network calculations.
  * [Module 0, Install GeoDMS GUI and setup a configuration](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-0,-Install-GeoDMS-GUI-and-setup-a-configuration)
  * [Module 1, basic concepts](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-1,-Learning-the-basic-concepts-of-GeoDMS)
  * [Module 6a, networks over a road network](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-6a,-Working-with-networks-over-a-road-network)
  * [Module 7, allocating land use](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-7,-Allocating-land-use)
  * [Deepening III, Python and GeoDMS side by side](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Deepening-III,-Python-and-GeoDMS-side-by-side)

## Methods

* [Land use modelling](https://github.com/ObjectVision/LandUseModelling/wiki) describes the methods behind the land-use models.
  * [Discrete allocation](https://github.com/ObjectVision/LandUseModelling/wiki/Discrete-Allocation)
  * [Continuous allocation](https://github.com/ObjectVision/LandUseModelling/wiki/Continuous-Allocation)
  * [Suitability](https://github.com/ObjectVision/LandUseModelling/wiki/Suitability)
  * [LUISA](https://github.com/ObjectVision/LandUseModelling/wiki/LUISA)
  * [Land Use Scanner](https://github.com/ObjectVision/LandUseModelling/wiki/Land-Use-Scanner)
  * [EUClueScanner](https://github.com/ObjectVision/LandUseModelling/wiki/EUClueScanner)
  * [Literature](https://github.com/ObjectVision/LandUseModelling/wiki/Literature-about-land-use-modelling)
* [Accessibility modelling](https://github.com/ObjectVision/AccessibilityModelling/wiki) describes the methods behind the network models.
  * [Building a routable network](https://github.com/ObjectVision/AccessibilityModelling/wiki/Building-a-routable-network)
  * [Origin-destination matrix](https://github.com/ObjectVision/AccessibilityModelling/wiki/Origin-Destination-matrix-%28trip-table%29)
  * [Isochrones and catchment areas](https://github.com/ObjectVision/AccessibilityModelling/wiki/Isochrones-and-catchment-areas)
  * [Spatial interaction models](https://github.com/ObjectVision/AccessibilityModelling/wiki/Spatial-Interaction-Models)
  * [Public transport routing](https://github.com/ObjectVision/AccessibilityModelling/wiki/Public-transport-routing)
  * [Distance decay functions](https://github.com/ObjectVision/AccessibilityModelling/wiki/Distance-decay-functions)

## Models

* [RSopen](https://github.com/ObjectVision/RSopen/wiki) is the open-source version of the RuimteScanner 2.0, the spatial allocation model of PBL. Its wiki is in Dutch, and part of it is also in English, starting from its [English home page](https://github.com/ObjectVision/RSopen/wiki/EN-Home).
  * [Introductie](https://github.com/ObjectVision/RSopen/wiki/Introductie)
  * [Modelstructuur op hoofdlijnen](https://github.com/ObjectVision/RSopen/wiki/Modelstructuur-op-hoofdlijnen)
  * [Allocatieprocedure in formules](https://github.com/ObjectVision/RSopen/wiki/Allocatie-procedure-in-formules)
  * [Installatie-tutorial](https://github.com/ObjectVision/RSopen/wiki/Installatie-tutorial)
* [CRISP](https://github.com/ObjectVision/CRISP/wiki), Cities and Rural Integrated Spatial Projections, projects built-up land and population on a global grid of 1 km cells, for the Joint Research Centre of the European Commission.
  * [Model mechanics](https://github.com/ObjectVision/CRISP/wiki/Model-mechanics)
  * [Geography](https://github.com/ObjectVision/CRISP/wiki/Geography)
  * [Calibration](https://github.com/ObjectVision/CRISP/wiki/Calibration)
  * [Built-up allocation](https://github.com/ObjectVision/CRISP/wiki/Built-up-allocation)
  * [Population allocation](https://github.com/ObjectVision/CRISP/wiki/Population-allocation)
  * [Tutorial](https://github.com/ObjectVision/CRISP/wiki/Tutorial)
* [NetworkModel PBL](https://github.com/ObjectVision/NetworkModel_PBL/wiki) is the network model of PBL for the Netherlands, which computes journeys by public transport, by car, by bicycle and on foot.
  * [How to run the model](https://github.com/ObjectVision/NetworkModel_PBL/wiki/How-to-run-the-model)
  * [Public transport network in a time window](https://github.com/ObjectVision/NetworkModel_PBL/wiki/Public-transport-network-in-a-time-window)
  * [Validating the Pareto front](https://github.com/ObjectVision/NetworkModel_PBL/wiki/Validating-the-Pareto-front)
* [NetworkModel EU](https://github.com/ObjectVision/NetworkModel_EU/wiki) is the accessibility and network model for Europe of the Joint Research Centre.
  * [The pipeline in plain words](https://github.com/ObjectVision/NetworkModel_EU/wiki/The-pipeline-in-plain-words)
  * [GeoDMS OD matrix and choice set](https://github.com/ObjectVision/NetworkModel_EU/wiki/GeoDMS-OD-matrix-and-choice-set)
  * [The facility location model explained](https://github.com/ObjectVision/NetworkModel_EU/wiki/The-facility-location-model-explained)
  * [The lambda sweep and the Pareto frontier](https://github.com/ObjectVision/NetworkModel_EU/wiki/The-lambda-sweep-and-the-Pareto-frontier)

## Tools

* [BAG-Tools](https://github.com/ObjectVision/BAG-Tools/wiki) imports the national extract of the BAG, the Dutch register of addresses and buildings, and makes snapshots of it for GeoDMS models.
  * [BAG](https://github.com/ObjectVision/BAG-Tools/wiki/BAG)
  * [GeoCode](https://github.com/ObjectVision/BAG-Tools/wiki/GeoCode)
  * [How to use the MakeSnapshot script](https://github.com/ObjectVision/BAG-Tools/wiki/How-to-use-the-MakeSnapshot-Script)
* [Pand Hoogte Nederland](https://github.com/ObjectVision/PandHoogteNederland/wiki) determines the height of buildings from the AHN elevation data and adds it to the BAG. Its wiki is in Dutch.
  * [Methodiek](https://github.com/ObjectVision/PandHoogteNederland/wiki/Methodiek)

## Testing GeoDMS

* [GeoDMS-Test](https://github.com/ObjectVision/GeoDMS-Test/wiki) describes the unit and regression tests of GeoDMS.
  * [Test references and report generation](https://github.com/ObjectVision/GeoDMS-Test/wiki/Test-references-and-report-generation)
