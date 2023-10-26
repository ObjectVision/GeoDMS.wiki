_[[User Guide GeoDMS GUI]]_ - detail pages

## introduction
Detail Pages present a detailed overview on the active [[Tree Item]]. 

## generic properties<BR>
This page presents the most relevant properties of a Tree Item and it's [[domain unit]] and [[values units]] (if applicable). 
[[images/GUI/detail_page_generic.png]]

This detail page shows:
- The full name, status, label, description and [[Values type]] of item and if configured the class diagram to be used for classification of the data.

And, if the tree item is a data item: 
- A calculation rule (expression) for a data item for which an expression is configured. The ParseResult and CacheEntry are based on this calculation rule. 
- A storage for a data item read from a data source, with an indicator if the storage is ReadOnly or read and write and optional a SqlString.
- The Domain Unit for which the item is available, including the element type, if relevant the geographic projection and the range (nr elements) of the domain.
- The Values Unit in which the data item is configured, including the element type, the metric, the range of the values, the number of elements and, if configured, the classification scheme for the values unit.

## explore accessible namespaces 
[[images/GUI/detail_page_explore.png]]

## all/non-default properties 
[[images/GUI/detail_page_properties.png]]

## configuration
[[images/GUI/detail_page_configuration.png]]

## source description 
[[images/GUI/detail_page_source.png]]

## meta information reference 
[[images/GUI/detail_page_meta.png]]
