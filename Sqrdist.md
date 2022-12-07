---
title: Sqrdist
permalink: /Sqrdist/
---

*[Geometric functions](/Geometric_functions "wikilink")
sq(ua)r(e)dist(ance)*

## syntax

-   sqrdist(*destination*, *origin*)

## definition

sqrdist(*destination*, *origin*) calculates the **square distance
between *origin* and *destination* [points](/point "wikilink")** of the
same [domain unit](/domain_unit "wikilink").

The resulting [data item](/data_item "wikilink") has a float32 [value
type](/value_type "wikilink") without [metric](/metric "wikilink"). Use
the [value](/value "wikilink") function to convert the result to the
requested [values unit](/values_unit "wikilink").

## description

The sqrdist calculates faster than the [dist](/dist "wikilink") function
and can be used if only the distance order is relevant.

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

[`attribute`](/attribute "wikilink")<m2>` sqrdistOD (ADomain) := value(`**`sqrdist`**`(destination, origin), m2);`

|                  |                  |           |               |
|------------------|------------------|-----------|---------------|
| destination      | origin           |           | **sqrdistOD** |
| {401331, 115135} | {401331, 115135} | **0**     |               |
| {399501, 111793} | {399476, 111803} | **725**   |               |
| {399339, 114883} | {399289, 114903} | **2900**  |               |
| {401804, 111323} | {401729, 111353} | **6525**  |               |
| {398796, 111701} | {398696, 111741} | **11600** |               |

*ADomain, nr of rows = 5*

## see also

-   [dist](/dist "wikilink")