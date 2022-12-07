---
title: Module 1b: Learning the basic concepts of GeoDMS, understanding units
permalink: /Module_1b:_Learning_the_basic_concepts_of_GeoDMS,_understanding_units/
---

__NOTOC__

[<File:Academy.png>](/File:Academy.png "wikilink")
[<File:Unit.png>](/File:Unit.png "wikilink")

*learning objective: understanding units and how to use them in the
GeoDMS*

## introduction

The [GeoDMS](/GeoDMS "wikilink") calculates with [data
items.](/Data_item "wikilink") To understand the semantics of those
[data items](/data_item "wikilink"), items are structured and in order
to check the calculation logic, units are used.

A [unit](/unit "wikilink") in the [GeoDMS](/GeoDMS "wikilink") defines
type, meaning and the range of the data used in the model.

In previous modules, we learned that for [data
items](/Data_item "wikilink") we always need to configure a [values
unit](/values_unit "wikilink") and, if the data item is an
[attribute](/attribute "wikilink"), also a [domain
unit.](/Domain_unit "wikilink")

Values units and domain units are not two separated worlds of units,
they only differ in the role they play. To make this clear, we will use
an example of an attribute with the area of each province in the
Netherlands.

## values unit

In its role as a [values unit](/values_unit "wikilink"), a
[unit](/unit "wikilink") defines how to interpret the values of a [data
item](/data_item "wikilink"). The values unit, in this example, is
square meters (or a similar unit like hectare or km2).

This [values unit](/values_unit "wikilink") gives meaning to a value in
the attribute, the area of a province is not x but x square meter.

Each unit configured in a [GeoDMS](/GeoDMS "wikilink") configuration can
be used as [values unit](/values_unit "wikilink"). A values unit consist
of two components:

1.  required, the [value type](/value_type "wikilink"). This type
    indicates which type of data is described by the values unit, for
    example numeric, string, boolean data. If the data is numeric it
    also describes if the data is a (un)signed integer, floating point
    or two-dimenionsal (coordinates) and the size (in bits) needed to
    store the data. See [value types](/Value_Type "wikilink") for an
    overview of all available types.
2.  optional, the [metric](/metric "wikilink"). To understand the
    concept of [metric](/metric "wikilink"), think about the physics
    lessons at your high school. Like with data, you can also calculate
    with units. Starting with a [set of base
    units](/wikipedia:Unit_of_measurement "wikilink"), other units can
    be derived and used as valid units for derived calculations. The
    square meter unit in our example is based on the multiplication of
    two times the base unit meter. The metric plays an important role in
    understanding data items, but also in checking modelling logic.

With the values unit you implicitly or explicitly define the set of
allowed values, the so-called range. In the [value
type](/Value_Type "wikilink") table you can find the default minimum and
maximum value for each [value type](/Value_Type "wikilink").

By configuring the [range](/range "wikilink"), you can explicitly limit
the default range of the [value type](/value_type "wikilink"), in our
example the range of the square meters could be configured to values of
zero and higher (as values indicating square meters could not be
negative).

This could be used to check for model inconsistencies.

*Reading tip: for more information and examples see [values
unit](/values_unit "wikilink") and [metric](/metric "wikilink")*

## domain unit

Some [unit](/unit "wikilink")s also serve a role as determining the
number of elements ([cardinality)](/Cardinality "wikilink") of the data
item. This role is called the [domain unit](/domain_unit "wikilink").

In our example, the [domain unit](/domain_unit "wikilink") is the
Province. Each [attribute](/attribute "wikilink") with this [domain
unit](/domain_unit "wikilink") describes an aspect of a province in the
Netherlands. And is thus a set of 12 elements in a defined order.

The [domain unit](/domain_unit "wikilink") configures the entity/table
to which the attribute belongs. It defines the number of elements and
the order or position within an [attribute](/attribute "wikilink").

This definition results in a selection of [value
types](/value_type "wikilink") that can be used for
[units](/Unit "wikilink") to serve in a role as [domain
unit](/domain_unit "wikilink"). See in the table [value
type](/value_type "wikilink"), the column: CanBeDomainUnit

The number of elements of the [domain unit](/domain_unit "wikilink") is
usually explicitly configured (with the [NrofRows](/NrofRows "wikilink")
[property in the](/Property "wikilink") [Range](/Range "wikilink")
function) or derived from a [Data source](/Data_source "wikilink").

*Reading tip: for more information and examples see [domain
unit](/domain_unit "wikilink")*

## try it yourself!

In this exercise, you will learn how to configure units and use units.

-   Download the project
    [here](https://www.geodms.nl/downloads/GeoDMS_Academy/basics_understanding_units.zip)
    and unzip the downloaded project file to a projDir like
    C:/prj/GeoDMSAcadamy.
-   open the file *exercise.dms* (in the cfg subfolder of your
    downloaded project) with a [text
    editor](/Configuration_File_Editor "wikilink"). In this
    configuration a source file with OSM highways for Amsterdam is
    configured.
-   Configure the units needed to calculate the travel time along each
    highway segment. Use as travel speed 100 km/hr. Tip: use the [Arc
    length](/Arc_length "wikilink") function to calculate the road
    length.
-   In the data subfolder you also find a shape file with provinces.
    Configure a province [domain unit](/domain_unit "wikilink") based on
    this province shape file. Hint: see [ESRI
    Shapefile](/ESRI_Shapefile "wikilink").

First try to figure it out yourself. The configuration with the results
is also available in the downloaded project, just open the *result.dms*
file with the [GeoDMS GUI](/GeoDMS_GUI "wikilink") in the cfg subfolder
of your downloaded project.

The result configuration shows an example for a working implementation.

------------------------------------------------------------------------

[Go to **previous** module: Module 1a: Learning the basic concepts of
GeoDMS, naming items and
namespaces](/Module_1a:_Learning_the_basic_concepts_of_GeoDMS,_naming_items_and_namespaces "wikilink")

[Go to **next** module: Module 1c: Learning the basic concepts of
GeoDMS, calculations over multiple
domains](/Module_1c:_Learning_the_basic_concepts_of_GeoDMS,_calculations_over_multiple_domains "wikilink")