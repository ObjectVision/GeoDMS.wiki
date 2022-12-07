---
title: GeoDmsPlatform
permalink: /GeoDmsPlatform/
---

*[Miscellaneous functions](/Miscellaneous_functions "wikilink")
GeoDmsPlatform*

## syntax

-   GeoDmsPlatform()

## definition

GeoDmsPlatform() results in a string [parameter](/parameter "wikilink")
indicating if the running [GeoDMS](/GeoDMS "wikilink") executable is a
**Win32 or X64 version**.

## description

GeoDmsPlatform() is a [session-specific](/session-specific "wikilink")
function.

## since version

7.018

## example

[`parameter`](/parameter "wikilink")<string>` GeoDmsPlatform := `**`GeoDmsPlatform`**`();`

*result: GeoDmsPlatform = Win32 or GeoDmsPlatform = X64*