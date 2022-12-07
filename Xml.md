---
title: Xml
permalink: /Xml/
---

[1](https://en.wikipedia.org/wiki/XML%7CXML) (Extensible Markup
Language) is a markup language often used as exchange format for primary
data. With the [GeoDMS](/GeoDMS "wikilink") data can be read from xml
files in two steps:

1.  Use the [str StorageManager](/str_StorageManager "wikilink") to read
    the xml data in a string [data items](/data_item "wikilink").
2.  Use the [parse_xml](/parse_xml "wikilink") function to convert the
    xml data with an xml scheme into a set of configured [data
    items](/data_item "wikilink").

## gml

Geographic vector data can also be stored in XML files, often embedded
in [GML](https://en.wikipedia.org/wiki/Geography_Markup_Language). [GML
(Geography Markup
Language)](https://en.wikipedia.org/wiki/Geography_Markup_Language) is
the XML grammar defined by the [Open Geospatial Consortium
(OGC)](https://www.ogc.org) to express geographical features.

The [GeoDMS](/GeoDMS "wikilink") can read this type of data from XML/GML
files, but it requires some processing (especially for polygon data).
The following examples show how to read and process this type of data to
use it in GeoDMS projects:

-   [Polygon features from XML_GML
    files](/Polygon_features_from_XML_GML_files "wikilink") (BAG panden)
-   [Point features from XML_GML
    files](/Point_features_from_XML_GML_files "wikilink") (BAG
    verblijfsobjecten)