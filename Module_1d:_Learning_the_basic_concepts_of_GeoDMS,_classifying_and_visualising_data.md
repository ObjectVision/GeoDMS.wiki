---
title: Module 1d: Learning the basic concepts of GeoDMS, classifying and visualising data
permalink: /Module_1d:_Learning_the_basic_concepts_of_GeoDMS,_classifying_and_visualising_data/
---

[<File:Academy.png>](/File:Academy.png "wikilink")
[<File:Class.png>](/File:Class.png "wikilink")

*learning objective: Learning how to classify your data and or use code
units for visualisations*

## introduction

An intuitive way of working with multiple [domain
units](/Domain_unit "wikilink") is classifying your data, e.g. to
visualise data in maps.

Start this module by downloading the example project
[here](https://www.geodms.nl/downloads/GeoDMS_Academy/basics_classify_and_visualise.zip),
unzip the downloaded project file to a projDir like C:/prj/GeoDMSAcadamy
and open the file: *exercise.dms* in the cfg subfolder of your
downloaded project with the [GeoDMS GUI](/GeoDMS_GUI "wikilink").

Double click on the item: *SourceData/province/inwoners* in the
Treeview, a map appears, with a default classification made by the
[GeoDMS GUI](/GeoDMS_GUI "wikilink").

In this map we see that the [attribute](/attribute "wikilink"):
*nrinhabitants* is classified into 8 classes. In the legend we see for
the layer the class number (0..7), the lower class break and the number
of occurrences of the provinces for this class.

So in this example the original [domain unit](/domain_unit "wikilink")
province with 12 entries is classified to a new class [domain
unit](/domain_unit "wikilink") with 8 entries.

*Classifying your data in the [GeoDMS](/GeoDMS "wikilink") means an
original numeric [attribute](/attribute "wikilink") is related to a
class unit with a class breaks [attribute](/attribute "wikilink").*

The number of classes is usually (much) smaller than the number of
entries in the original domain. A class unit is therefore useful for
instance to configure [visualisation
style](/Visualisation_Style "wikilink"), like colors, symbols or pen
styles.

## class unit

In the example, the class unit was configured implicitly. This is nice
to make a default map, but if we want to configure our own number of
classes, class breaks and [visualisation
styles](/Visualisation_Style "wikilink"), we need to configure a class
unit explicitly.

See the m4_k [domain unit](/domain_unit "wikilink") of example 1 on the
[classification](/classification "wikilink") page for an example on how
to configure a class unit. Some relevant characteristics of such a class
[domain unit](/domain_unit "wikilink") are:

-   The [value type](/value_type "wikilink") of the [domain
    unit](/domain_unit "wikilink") is usually uint8, as the number of
    classes is usually less than 256.
-   The number of rows is usually explicitly configured with the
    [NrofRows](/NrofRows "wikilink") property or with the
    [range](/range "wikilink") function.
-   A ClassBreak [attribute](/attribute "wikilink") is configured,
    usually as [subitem](/subitem "wikilink") of the class unit, with
    the [values unit](/values_unit "wikilink") of the item in the
    original [domain](/Domain_unit "wikilink") to be classified and with
    the [DialogType](/DialogType "wikilink") property configured to:
    "Classification". The ClassBreak item configures the start/lowest
    value of the class. The end/highest value of the class is the
    ClassBreak value of the next entry. The last class always has an
    open end.
-   One or more [visualisation styles](/Visualisation_Style "wikilink"),
    like colors, pen styles, symbols are configured as
    [attributes](/Attribute "wikilink") for this domain.

### how to use a configured class unit to make a classified map?

There are two ways how [attributes](/Attribute "wikilink") in the
original [domain](/Domain_unit "wikilink") can be related to the class
unit in order to make a classified map:

1.  by classifying the data with the [classify](/classify "wikilink")
    function, resulting in a new [attribute](/attribute "wikilink") with
    the [index numbers](/index_numbers "wikilink") of the class unit (a
    [relation](/relation "wikilink")).
    In the example the configuration would look like this (assume we
    configured a province_size class unit with a ClassBreaks
    [attribute](/attribute "wikilink")) in the Classifications
    [container](/container "wikilink"):

    [`attribute`](/attribute "wikilink")<Classifications/province_size>` province_size_rel(.) := `[`classify`](/classify "wikilink")`(inwoners, Classifications/province_size/ClassBreaks);`

2.  by using the [cdf](/cdf "wikilink") property. The
    [cdf](/cdf "wikilink") [property](/property "wikilink") can be
    configured for the orginal item (inwoners) with a reference to the
    same ClassBreaks item. The cdf property could also be configured for
    the [values unit](/values_unit "wikilink") (in this case nr_inh).

In both cases a classified thematic map is made if the resulting items
from option 1 or 2 is requested in a map view.

The difference is that with option 1, a new
[relation](/relation "wikilink") is configured explicitly (and can also
be used for other purposes like aggregating data), while in the second
example the classification is made implicitly by the [GeoDMS
GUI](/GeoDMS_GUI "wikilink") (like with the default classification)

## visualisation styles

For each class in a class unit, one or more [visualisation
styles](/Visualisation_Style "wikilink") can be configured. The
[DialogType](/DialogType "wikilink") classification is used to indicate
for which purpose the style is used.

it is important to understand your data, especially the [feature
attribute](/feature_attribute "wikilink"). [Visualisation
styles](/Visualisation_Style "wikilink") differ for
[point](/point "wikilink"), [arc](/arc "wikilink"),
[polygon](/polygon "wikilink") and [grid](/grid "wikilink") data.

See the pages: [visualisation styles](/Visualisation_Style "wikilink")
for how to configure different styles.

## class versus code units

There is a difference between class units and code units.

Code units define the unique occurences of categorical data. Think for
example of the energy labels of residences, This is a limited list of
labels from A to G.

Code units can also be used to make thematic maps, which [visualisation
styles](/Visualisation_Style "wikilink") configured for each code.

Code units are often initially configured with a
[unique](/unique "wikilink") function, but if the number of entries is
known, it is advised to configure the number of rows explicitly.

An example of a code unit:

[`unit`](/unit "wikilink")<uint8>` EnergyLabel: `[`nrofrows`](/NrofRows "wikilink")` = 7`
`{`
`   `[`attribute`](/attribute "wikilink")<string>` code      : `[`DialogType`](/DialogType "wikilink")` = "LabelText", ['A','B','C','D','E','F','G'];`
`   `[`attribute`](/attribute "wikilink")<uint32>` BrushColor: `[`DialogType`](/DialogType "wikilink")` = "BrushColor",[rgb(0,255,0),rgb(35,215,0),rgb(70,175,0),rgb(105,140,0),rgb(140,105,0),rgb(175,70,0),rgb(210,35,10),rgb(255,0,0)]; `
`}`

*Class units (with a class break [attribute](/attribute "wikilink")) are
in use to classify numerical [attribute](/attribute "wikilink"), code
units define the set of unique occurences of categorized
[attributes](/Attribute "wikilink").*

The [relation](/relation "wikilink") towards the code unit is usually
configured with a [rlookup](/rlookup "wikilink") function towards the
attribute with the unique codes.

## try it yourself!

In the example configuration, configure:

1.  the 2 options (see how to refer to a class unit) to make a thematic
    map of the inwoners [attribute](/attribute "wikilink") with
    different colors for each class
2.  code units for the landsdeel and the ligging
3.  the attributes to make thematic attributes for landsdeel and
    ligging. *Tip: use the [unique](/unique "wikilink") operator to make
    your code unit.*

First try to figure it out yourself. The configuration with the results
is also available in the downloaded project, just open the *result.dms*
file with the [GeoDMS GUI](/GeoDMS_GUI "wikilink") in the cfg subfolder
of your downloaded project.

------------------------------------------------------------------------

[Go to **previous** module: Module 1c: Learning the basic concepts of
GeoDMS, calculations over multiple
domains](/Module_1c:_Learning_the_basic_concepts_of_GeoDMS,_calculations_over_multiple_domains "wikilink")

[Go to **next** module: Module 2: Loading and storing data
sources](/Module_2:_Loading_and_storing_data_sources "wikilink")