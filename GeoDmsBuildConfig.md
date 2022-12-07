---
title: GeoDmsBuildConfig
permalink: /GeoDmsBuildConfig/
---

*[Miscellaneous functions](/Miscellaneous_functions "wikilink")
GeoDmsBuildConfig*

## syntax

-   GeoDmsBuildConfig()

## definition

GeoDmsBuildConfig() results in a string
[parameter](/parameter "wikilink") indicating if the running
[GeoDMS](/GeoDMS "wikilink") executable is a **Release** or **Debug**
version.

## description

GeoDmsBuildConfig() is a
[session-specific](/session-specific "wikilink") function.

## since version

7.018

## example

[`parameter`](/parameter "wikilink")<string>` GeoDmsBuildConfig := `**`GeoDmsBuildConfig`**`();`

*result: GeoDmsBuildConfig = Release or GeoDmsBuildConfig = Debug*