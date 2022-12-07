---
title: Module 2: Loading and storing data sources
permalink: /Module_2:_Loading_and_storing_data_sources/
---

__NOTOC__

[<File:Academy.png>](/File:Academy.png "wikilink")
[<File:Database-file.png>](/File:Database-file.png "wikilink")

*learning objective: How to configure data sources in a
[GeoDMS](/GeoDMS "wikilink") project*

## introduction

In module 1 we discussed the basic concepts of the
[GeoDMS](/GeoDMS "wikilink"). Now we go back to the main workflow in
most projects.

The [GeoDMS](/GeoDMS "wikilink") is intended to model with data, not to
collect it. We usually we start with loading (reading) data from one or
more sources. The [GeoDMS](/GeoDMS "wikilink") calculates results, which
then could be stored (exported) in new files.

In this module you will learn how to configure relevant data sources to
read data from or to write data to.

## loading versus storing

**Loading** (or reading) data is done by configuring a connection from a
[data item](/data_item "wikilink") to a [data
source](/data_source "wikilink")(file/database). If the data from the
source is needed for a calculation or visualisation, the
[GeoDMS](/GeoDMS "wikilink") will load the data from the source in the
memory of your machine.

**Storing** (or exporting) data is also done by configuring a connection
from a [data item](/data_item "wikilink") is to a [data
source](/data_source "wikilink"), but also an
[expression](/expression "wikilink") need to be configured for the [data
item](/tree_item "wikilink") with the storage configured. The results,
if requested (e.g. in a map/table view), are calculated, presented and
exported to the configured data source.

For both loading and storing data, we use a software component, called a
[StorageManager](/StorageManager "wikilink").

In the following three modules you will learn how to configure data
sources for:

[Module 2A: Loading different data
sources](/Module_2A:_Loading_different_data_sources "wikilink")

[Module 2B: Storing different data
sources](/Module_2B:_Storing_different_data_sources "wikilink")

[Module 2C: GeoDMS own data
formats](/Module_2C:_GeoDMS_own_data_formats "wikilink")

------------------------------------------------------------------------

[Go to **previous** module: Module 1d: Learning the basic concepts of
GeoDMS, classifying and visualising
data](/Module_1d:_Learning_the_basic_concepts_of_GeoDMS,_classifying_and_visualising_data "wikilink")

[Go to **next** module: Module 2A: Loading different data
sources](/Module_2A:_Loading_different_data_sources "wikilink")