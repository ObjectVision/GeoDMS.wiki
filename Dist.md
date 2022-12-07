---
title: Dist
permalink: /Dist/
---

*[Geometric functions](/Geometric_functions "wikilink") dist(ance)*

## syntax

-   dist(*destination*, *origin*)

## definition

dist(*destination*, *origin*) calculates the **distance between *origin*
and *destination* points** of the same [domain
unit](/domain_unit "wikilink").

The resulting [data item](/data_item "wikilink") has a float32 [value
type](/value_type "wikilink") without [metric](/metric "wikilink"). Use
the [value](/value "wikilink") function to convert the result to the
requested [values unit](/values_unit "wikilink").

## description

Use the [sqrdist](/sqrdist "wikilink") function if only the distance
order is relevant as the [sqrdist](/sqrdist "wikilink") calculates
faster.

## applies to

-   *destination* and *origin* are [data items](/data_item "wikilink")
    with Point [value type](/value_type "wikilink")

## conditions

The [values unit](/values_unit "wikilink") and [domain
unit](/domain_unit "wikilink") of the *destination* and *origin*
[arguments](/argument "wikilink") must match.

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<meter>` distOD (ADomain) := value(`**`dist`**`(destination, origin), meter);`

|                  |                  |           |            |
|------------------|------------------|-----------|------------|
| destination      | origin           |           | **distOD** |
| {401331, 115135} | {401331, 115135} | **0**     |            |
| {399501, 111793} | {399476, 111803} | **26.9**  |            |
| {399339, 114883} | {399289, 114903} | **53.9**  |            |
| {401804, 111323} | {401729, 111353} | **80.8**  |            |
| {398796, 111701} | {398696, 111741} | **107.7** |            |

*ADomain, nr of rows = 5*

## see also

-   [sqrdist](/sqrdist "wikilink")