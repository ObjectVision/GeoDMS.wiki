---
title: Module 1c: Learning the basic concepts of GeoDMS, calculations over multiple domains
permalink: /Module_1c:_Learning_the_basic_concepts_of_GeoDMS,_calculations_over_multiple_domains/
---

[<File:Academy.png>](/File:Academy.png "wikilink")
[<File:Join.png>](/File:Join.png "wikilink")

*learning objective: Learning how to make calculations with multiple
domains*

## introduction

In modelling, data often needs to be related and or (dis)aggregated
between multiple [domain units](/Domain_unit "wikilink"). In a
relational database model this is done by joins and group by statements.

In [GeoDMS](/GeoDMS "wikilink") configurations, usually multiple [domain
units](/Domain_unit "wikilink") occur. Explicitly configured
[relations](/Relation "wikilink") are used to make calculations over
these different [domain units](/Domain_unit "wikilink").

## relation

A [relation](/relation "wikilink") is an
[attribute](/attribute "wikilink") that relates two [domain
units](/Domain_unit "wikilink") and is used if data is calculated
between those domains.

The relation attribute indicates for each element in [domain
unit](/domain_unit "wikilink") A, what the related position ([index
number)](/Index_numbers "wikilink") in [domain
unit](/domain_unit "wikilink") B is. So, for example, the first row in a
municipality table relates to the third row in a province table.

The values unit of the relation are the positions in the related [domain
unit](/domain_unit "wikilink").

In module 1b, we learned that the domain unit defines the positions in a
domain. Combining this, results in the definition of a relation:

*A relation is an [attribute](/attribute "wikilink") with as [domain
unit:](/Domain_unit "wikilink") unit A and as [values
unit](/values_unit "wikilink") domain unit: unit B. This attribute is
needed to relate attributes between domain units A and B.*

*It is a [naming convention](/Naming_conventions "wikilink") to use the
name of the [domain unit](/domain_unit "wikilink") with the suffix _rel
as name of the relation. So a relation towards a country should be
named: country_rel.*

By using relations ([index numbers](/index_numbers "wikilink")),
calculating attributes between domains becomes very fast.

## how to make a relation

The [GeoDMS](/GeoDMS "wikilink") has multiple functions resulting in a
[relation](/relation "wikilink"). In this module we will look at 3
possible ways to make such a [relation](/relation "wikilink"):

-   based on attributes with code/keys that can be used to calculate a
    [relation](/relation "wikilink"). Assume that we have a CBS
    neighbourhood table with a CBS municipality code as an attribute. We
    can use the [rlookup](/rlookup "wikilink") function to create a
    [relation](/relation "wikilink") based on this
    [attribute](/attribute "wikilink").
-   use a geographic relation. For instance with the [point in
    polygon](/point_in_polygon "wikilink") function you can make a
    [relation](/relation "wikilink") from a [domain
    unit](/domain_unit "wikilink") with a set of
    [points](/Point "wikilink") and a [domain
    unit](/domain_unit "wikilink") with a set of
    [polygons.](/Polygon "wikilink")
-   based on a classification. With a [classify
    functions](/classify_functions "wikilink") numeric [data
    items](/Data_item "wikilink") can be classified to class units.

More [functions](/Operators_and_functions "wikilink") in the
[GeoDMS](/GeoDMS "wikilink") results in
[relations](/Relation "wikilink"), see the specific signature of the
[function](/Operators_and_functions "wikilink")

## how to use a relation

In calculations with [attributes](/Attribute "wikilink") from different
[domain units](/Domain_unit "wikilink"),
[relations](/Relation "wikilink") are used. In this module we will look
at two examples:

-   subsets: Selections are made with the [subset](/subset "wikilink")
    function. This results in a new [domain
    unit](/domain_unit "wikilink") and a
    [relation](/relation "wikilink") (*nr_OrgEntity*) from the new
    [domain unit](/domain_unit "wikilink") towards the original [domain
    unit](/domain_unit "wikilink").
    We often see the construction:

[`attribute`](/attribute "wikilink")`<`[`ValuesUnit`](/ValuesUnit "wikilink")`> selection_att (selected_domain) := org_domain/att`[`[nr`](/Lookup "wikilink")`_OrgEntity] `

The [lookup](/lookup "wikilink") function is used to relate attributes
from the original towards the new selection domain.

-   aggregations: With [relations](/Relation "wikilink"), aggregations
    can be configured, e.g. to calculate the number of inhabitants per
    municipality, based on the number of inhabitants per neighbourhood
    and the [relation](/relation "wikilink") from neighbourhoud to
    municipality, with a construction like:

[`attribute`](/attribute "wikilink")<nr_inh>` nr_inhabitants (municipality) := `[`sum`](/sum "wikilink")`(neighboorhoud/nr_inhabitants, neighboorhoud/municipality_rel);`

## try it yourself!

In this exercise, you will make a relation from the 4-digit-postcode
point (PC4_point) to the 2-digit-postcode point (PC2_point) and count
the numbers of 4-digit-postcode points (PC4_point) in a 2-digit-postcode
point (PC2_point).

-   Download the project
    [here](https://www.geodms.nl/downloads/GeoDMS_Academy/basics_multiple_domains.zip)
    and and unzip the downloaded project file to a projDir like
    C:/prj/GeoDMSAcadamy.
-   Open the file *exercise.dms* (in the cfg subfolder of your
    downloaded project) with a [text
    editor](/Configuration_File_Editor "wikilink").
-   Configure a new [domain unit](/domain_unit "wikilink") PC2_Points
    with the unique occurrences of PC2 codes in the PC4 domain. Tip:
    create a new [attribute](/attribute "wikilink") which the 2 left
    string characters of the PC4 code, use the
    [unique](/unique "wikilink") operator to configure the new [domain
    unit](/domain_unit "wikilink").
-   Create a [relation](/relation "wikilink") from the PC4_Points domain
    towards the new PC2_Points domain.
-   Next, try counting the number of PC4 points per PC2 point.

First try to figure it out yourself. The configuration with the results
is also available in the downloaded project, just open the *result.dms*
file with the [GeoDMS GUI](/GeoDMS_GUI "wikilink") in the cfg subfolder
of your downloaded project.

------------------------------------------------------------------------

[Go to **previous** module: Module 1b: Learning the basic concepts of
GeoDMS, understanding
units](/Module_1b:_Learning_the_basic_concepts_of_GeoDMS,_understanding_units "wikilink")

[Go to **next** module: Module 1d: Learning the basic concepts of
GeoDMS, classifying and visualising
data](/Module_1d:_Learning_the_basic_concepts_of_GeoDMS,_classifying_and_visualising_data "wikilink")