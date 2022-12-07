---
title: GeoDMSVersion
permalink: /GeoDMSVersion/
---

*[Miscellaneous functions](/Miscellaneous_functions "wikilink")
GeoDMSVersion*

## syntax

-   GeoDMSVersion()

## definition

GeoDmsVersion() results in a float64 [parameter](/parameter "wikilink")
with the **[GeoDMS](/GeoDMS "wikilink") version number**.

Up until version 8.045 its value was defined as MajorVersion + 0.001 \*
MinorVersion Since November 2022 we use [semantic
versioning](https://semver.org/), following the format
MajorVersion.MinorVersion.PatchNumber. The GeoDmsVersion() is now
defined as MajorVersion + 0.01 \* MinorVersion + 0.0001 \* PatchNumber;
the first semantic version number is 8.5.0 in order to order well with
earlier version numbers. In GeoDms v8.5.1, the result of the
GeoDmsVersion() is (the Float64 representation of) 8.0501.

## description

GeoDMSVersion() is a [session-specific](/session-specific "wikilink")
function.

## since version

5.61

## example

[`parameter`](/parameter "wikilink")<float64>` GeoDMSVersion := `**`GeoDMSVersion`**`();`

*result: GeoDMSVersion = 5.61*