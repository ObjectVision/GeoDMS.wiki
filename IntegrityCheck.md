---
title: IntegrityCheck
permalink: /IntegrityCheck/
---

## introduction

In modelling, especially when complexity rises, errors are easily made.

The [GeoDMS](/GeoDMS "wikilink") contains ways of assisting modeller's
on tracking down and solving errors, think for instance on [Unit_metric
consistency](/Unit_metric_consistency "wikilink").

Another useful feature is the configuration of integrity checks for
[data items](/data_item "wikilink")

An IntegrityCheck is used to check if an (intermediate) result meets
certain requirements, for instance that all values need to be within a
certain range or that no missing data may occur.

## examples

### No missing data

[`attribute`](/attribute "wikilink")<city>` city_rel (neighborhood) := rlookup(city_code, regions/city/city_code), `**`IntegrityCheck`**` = "`**`isDefined(city_rel)`**`";`

The [attributes](/attribute "wikilink") uses the
[lookup](/lookup "wikilink") function to find the [index
numbers](/index_numbers "wikilink") of the regions/city [domain
unit](/domain_unit "wikilink"), the configured IntegrityCheck checks if
for each neighborhood a city is found.

In such an IntegrityCheck it is allowed to refer to the item for which
the IntegrityCheck is configured, the [GeoDMS](/GeoDMS "wikilink") has a
workaround to work with such self references.

### Recent version

`container root: IntegrityCheck = "GeoDmsVersion() >= 7.123"`

This IntegrityCheck at the root container of the configuration checks if
the configuration is opened in a [GeoDMS](/GeoDMS "wikilink") version
7.123 or later.