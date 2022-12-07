---
title: GeoDmsTypeModel
permalink: /GeoDmsTypeModel/
---

*[Miscellaneous functions](/Miscellaneous_functions "wikilink")
GeoDmsTypeModel*

## syntax

-   GeoDmsTypeModel

## definition

GeoDmsTypeModel() results in a string [parameter](/parameter "wikilink")
indicating if the running [GeoDMS](/GeoDMS "wikilink") executable is
compiled with a **complete or express edition**.

## description

GeoDmsTypeModel() is a [session-specific](/session-specific "wikilink")
function.

## since version

7.159

## example

[`parameter`](/parameter "wikilink")<string>` GeoDmsTypeModel := `**`GeoDmsTypeModel`**`();`

*result: GeoDmsTypeModel = Complete Edition or GeoDmsTypeModel = Express
Edition*