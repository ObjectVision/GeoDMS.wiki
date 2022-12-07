---
title: Unit_metric consistency
permalink: /Unit_metric_consistency/
---

## Unit_metric consistency in calculations

The [GeoDMS](/GeoDMS "wikilink") controls the model logic by checking
the [metric](/metric "wikilink"), [domain
units](/domain_unit "wikilink") and [values
unit](/values_unit "wikilink") of each calculation step.

Three types of consistency checks are illustrated by the next example:

[`container`](/container "wikilink")` UnitConsistencies`
`{`
`   `[`container`](/container "wikilink")` Units`
`   {`
`      `[`unit`](/unit "wikilink")<uint32>`  NrInhabitants      := BaseUnit('NrInhabitants', 'uint32');`
`      `[`unit`](/unit "wikilink")<uint32>`  NrCows             := BaseUnit('NrCows', 'uint32');`
`      `[`unit`](/unit "wikilink")<float32>` NrHa               := BaseUnit('NrHa', 'float32');`
`      `[`unit`](/unit "wikilink")<float32>` NrInhabitantsPerHa := NrInhabitants / NrHa;`
`   }`
`   `[`container`](/container "wikilink")` RegionalInformation`
`   :  Using              = "Units",`
`   ,  StorageName = "%projDir%/data/regionalinfo.mdb"`
`   {`
`      `[`unit`](/unit "wikilink")<uint32>` Country: SqlString = "SELECT * FROM Country ORDER BY CountryID"`
`      {`
`         `[`attribute`](/attribute "wikilink")<NrInhabitants>` Inhabitants;`
`         `[`attribute`](/attribute "wikilink")<NrCows>`        Cows;`
`         `[`attribute`](/attribute "wikilink")<NrHa>`          Area; `
`      }`
`      `[`unit`](/unit "wikilink")<uint32>` EU15:  SqlString = "SELECT * FROM EU15 ORDER BY EU15ID"`
`      {`
`         `[`attribute`](/attribute "wikilink")<NrInhabitants>` Inhabitants;`
`         `[`attribute`](/attribute "wikilink")<NrHa>`          Area;`
`      }`
`      `[`container`](/container "wikilink")` Calculations: Using = "RegionalInformation"`
`      {`
`         `[`attribute`](/attribute "wikilink")<uint32>`             SumInhabitantsAndCows  (Country) := Country/Inhabitants + Country/Cows;`
`         `[`attribute`](/attribute "wikilink")<NrInhabitants>`      SumInhabitants         (Country) := Country/Inhabitants + EU15/Inhabitants;`
`         `[`attribute`](/attribute "wikilink")<NrInhabitantsPerHa>` NrInhabitantsPerHa     (Country) := Country/Inhabitants / Country/Area;`
`      }`
`   }`
`}`

## metric consistency

### introduction

The [metric](/metric "wikilink") indicates how the values of a data item
need to be interpreted. A parameter e.g. does not only have a value 300,
but a value of 300 meter (in which meter is the
[metric](/metric "wikilink") for this item).

The [GeoDMS](/GeoDMS "wikilink") is aware for each [operator &
function](/Operators_and_functions "wikilink") if and how [data
items](/data_item "wikilink") with a different
[metric](/metric "wikilink") can be combined. The parameter in meters
can for instance not be summed with a parameter in seconds, but it can
be divided by a parameter with as [metric](/metric "wikilink"): seconds.

The functionality to check the [metric](/metric "wikilink") in
calculations is an important quality control aspect of the
[GeoDMS](/GeoDMS "wikilink") and already has traced multiple errors in
incorrect factor and [metric](/metric "wikilink") combinations. To
facilitate this quality control, for each data item a
[metric](/metric "wikilink") needs to be configured. This
[metric](/metric "wikilink") is part of the configuration of the [values
unit](/values_unit "wikilink").

### error

In the example above, the first [attribute](/attribute "wikilink") in
the Calculations container, *SumInhabitantsAndCows* raises the following
error if the [data item](/data_item "wikilink") is requested.
[Image:unit_err1.jpg](/Image:unit_err1.jpg "wikilink")

The error generated is: "*Operator add Error: Arguments must have
compatible units, but arg1 has Metric NrInhabitants and arg2 has Metric
NrCows*".

This error is generated because the [metric](/metric "wikilink") of both
[units](/unit "wikilink") does not match (which is requested for the
[+](/add "wikilink") operator). It is not logical to add [data
items](/data_item "wikilink") with a different
[metric](/metric "wikilink"). For each [operator &
function](/Operators_and_functions "wikilink") is defined if the [data
items](/data_item "wikilink") need to match with regard to their
[metric](/metric "wikilink"), see the description of each [operator &
function](/Operators_and_functions "wikilink"). In case an
[expression](/expression "wikilink") is configured, conflicting with
these rules, an error is generated. If it is still desired to add the
number of cows with the number of people, they both should be configured
in a [values unit](/values_unit "wikilink") with the same
[metric](/metric "wikilink") (e.g. NrLivingCreatures).

## domain unit consistency

### introduction

Tthe [GeoDMS](/GeoDMS "wikilink") checks the consistency of the [domain
units](/domain_unit "wikilink") in calculations. Most [operator &
function](/Operators_and_functions "wikilink") can only combine [data
items](/data_item "wikilink") of the same [domain
unit](/domain_unit "wikilink"), except e.g. the relational functions

### error

The second [attribute](/attribute "wikilink") in the Calculations
container, SumInhabitants, tries to add the
[attribute](/attribute "wikilink") inhabitants per country with the
[attribute](/attribute "wikilink") inhabitants for EU15. This is not a
logical operation as only [\|data items](/data_item "wikilink") of the
same [domain unit](/domain_unit "wikilink") can be logically summed. The
following error is generated:

[Image:unit_err2.jpg](/Image:unit_err2.jpg "wikilink")

The error generated is: "*Domain unification of
/RegionalInformation/Country (: UInt32) with /RegionalInformation/EU15
(: UInt32) is not possible because of Domain incompatibiliy due to
missing or different calculation rule*"

This error indicates an inconsistency as the two [domain
units](/domain_unit "wikilink") (Country and EU15 in this example)
differ, which is not allowed for the [+](/add "wikilink") operator.
For each [operator & function](/Operators_and_functions "wikilink") is
defined if the [data items](/data_item "wikilink") need to match with
regard to their [domain units](/domain_unit "wikilink"), see the
description of each see the description of each [operator &
function](/Operators_and_functions "wikilink"). In case an
[expression](/expression "wikilink") is configured, conflicting with
these rules, an error is generated.

Domain inconsistencies do not occur for data items combined with
[parameters](/parameter "wikilink").

## value type consistency

### introduction

Within the [GeoDMS](/GeoDMS "wikilink") multiple [value
types](/Value_Type "wikilink") are used. We advice to use a [value
type](/value_type "wikilink") with the smallest size that fits to your
data. This make calculations faster and less memory consuming.

Combining data items with multiple [value types](/Value_Type "wikilink")
is not trivial. Therefore in many cases data items need to be casted to
other value types, before they can be combined in
[expressions](/expression "wikilink").

### error

The third derived attribute in the Calculations container,
NrInhabitantsPerHa, seems to have a logical expression. Still an error
is generated:

[Image:unit_err3.jpg](/Image:unit_err3.jpg "wikilink")

The error generated is: "*div Error: Cannot find operator for these
arguments. Possible cause: argument type mismatch. Check the types of
the used arguments*."

This error indicates the [GeoDMS](/GeoDMS "wikilink") can not divide
directly two [data items](/data_item "wikilink") with different [value
types](/Value_Type "wikilink") (in this case uint32 and float32).

For each [operator & function](/Operators_and_functions "wikilink") is
defined which [value types](/Value_Type "wikilink") can be combined. The
applies section of the documentation of each operator/function refers to
the valid signatures, describing the allowed combinations. In case an
[expression](/expression "wikilink") is configured, conflicting with
these rules, an error is generated. As the resulting [data
item](/data_item "wikilink") in the example is configured with a float32
[value type](/value_type "wikilink"), the divide operator also requests
float32 [data items](/data_item "wikilink").

The number of inhabitants supplier in the
[expression](/expression "wikilink") need to be converted to a float32
[value type](/value_type "wikilink"). See the Operator Group:
[Conversion](/Conversion_functions "wikilink") as part of the [operator
& function](/Operators_and_functions "wikilink") description for an
overview of all conversion functions.

The following [expression](/expression "wikilink") will solve the
problem:

`:= float32(Country/Inhabitants) / CountryInfo/Area; `

With this [expression](/expression "wikilink") the
[attribute](/attribute "wikilink") NrInhabitantsPerHa can be calculated.