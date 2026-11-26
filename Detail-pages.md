_[[User Guide GeoDMS GUI]]_ - detail pages

## introduction
Detail Pages give a detailed overview of the active [[Tree Item]]. 

## generic properties
![](images/GUI/detail_page_generic.png)

This page shows the most relevant [[properties|property]] of a Tree Item:
- The full name and, if configured, the label and the description.

If the tree item is a [[data item]], the page also shows: 
- The calculation rule (expression), if one is configured, and if applicable an instantiated from reference. 
- If applicable, the storage of a data item that is read from a data source, with a ReadOnly indicator and optionally a SqlString.
- The values unit of the data item. If applicable, this includes the element type, the metric, the range of the values, the [[number of elements|cardinality]] and, if configured, the classification scheme of the values unit. 
- The [[value type]], including range information such as the range and/or the NrElements.
- The domain unit for which the item is available. This includes the element type, the geographic projection if relevant, and the range (nr elements) of the domain.

## explore accessible namespaces 
![](images/GUI/detail_page_explore.png)<br>

This detail page shows the namespaces from which names are accessible to the active Tree Item, in
search order. Each namespace container is numbered in that order. An item name may already have
been found in an earlier container. Its row then stays visible, but it is muted and marked
_hidden by n_, where *n* is the number of the winning container.

Referred containers are shown separately. Lookup can continue from a parent into the referred-item
chain of that parent, but never from a referred item into the parent of that referred item. See
[[NameSpace]] for the complete search rules.

## all/non-default properties 
![](images/GUI/detail_page_properties.png)

This detail page has a toggle state with two options:
- All: all relevant properties of the active tree item are shown.
- Only non-default values: all properties of the active Tree Item that have a configured value (not the default value) are shown.

## configuration
![](images/GUI/detail_page_configuration.png)

The detail page shows the configuration syntax of the active tree item, and of its subitems if available.

## source description 
![](images/GUI/detail_page_source.png)

This detail page shows, if relevant, information about all sources used to calculate a data item. If a source property is configured for a data item, the page shows this information. If not, it shows the names of the data sources (files).

A [[StorageName]] configured on a container is reported for every item that is read from or written to that storage. It is therefore also reported for every item calculated from such an item elsewhere in the configuration.

Some items inside a storage container are neither read from the storage (they have their own calculation rule) nor written to it (the storage is [[StorageReadOnly]]). These items report no source of their own; the page lists what their suppliers read. For a subitem, the split between the _ReadOnly_ and _Non ReadOnly_ options follows the StorageReadOnly property of the container that carries the storage. The reason is that subitems do not inherit this property.

This detail page has a toggle state with five options:
- Configured: for storages with a configured Source property, the contents of these properties are shown. If there is none, the file/db names are shown.
- ReadOnly: all file/db names from which data is read (configured with StorageReadOnly = True).
- Non ReadOnly: all file/db names to which data is written. 
- All: all file/db names.
- Dataset information: (in development) information on the external data file(s). The page shows a selection of the relevant fields. The current implementation only supports data sources read with [[gdal.vect]].

## statistics

The Statistics page summarises the values of a data item. For a numeric sequence attribute,
`#Values` counts defined sequences, including empty sequences, and `#Nulls` counts undefined
sequences. The minimum, maximum, sum, average, variance and standard deviation use the
defined elements across all sequences. The page also reports the size of the sequence data.

The [[GeoDmsRun guide|User-Guide-GeoDMS-Run]] describes how to print this report with `@statistics`.

## meta information reference 
![](images/GUI/detail_page_meta.png)

For more information on a tree item, you can configure a URL [[property]] that refers to a document on the local machine or on the web. This detail page shows a reference to this document for the item with the URL property, and also for each of its [[subitem]]s.
