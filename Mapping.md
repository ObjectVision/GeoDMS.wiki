---
title: Mapping
permalink: /Mapping/
---

*[Relational functions](/Relational_functions "wikilink") mapping*

## syntax

-   mapping(*SrcUnit*, *DstUnit*)

## definition

mapping(*SrcUnit*, *DstUnit*) results in a [relational
attribute](/relation "wikilink") with the [index
numbers](/index_numbers "wikilink") of the [domain
unit](/domain_unit "wikilink") *DstUnit*. The resulting
[attribute](/attribute "wikilink") has as [values
unit](/values_unit "wikilink") *DstUnit* and as [domain
unit](/domain_unit "wikilink") *SrcUnit*.

## description

mapping(*SrcUnit*, *DstUnit*) is equivalent with
[convert](/convert "wikilink")([id](/id "wikilink")(*SrcUnit*),
*DstUnit*), but requires less memory.

## applies to

-   *SrcUnit*, *DstUnit* [units](/unit "wikilink") with [value
    types](/value_type "wikilink") of the group CanBeDomainUnit

## since version

7.119

## example

[`unit`](/unit "wikilink")<uint32>` RegionSrc: nrofrows = 5;`
[`unit`](/unit "wikilink")<uint32>` RegionDst: nrofrows = 5;`

[`attribute`](/attribute "wikilink")<Region>` RegionDst_rel (RegionSrc) := `**`mapping`**`(RegionSrc, RegionDst);`

|                   |
|-------------------|
| **RegionDst_rel** |
| **0**             |
| **1**             |
| **2**             |
| **3**             |
| **4**             |

*domain RegionSrc, nr of rows = 5*

## see also

-   [mapping_count](/mapping_count "wikilink")