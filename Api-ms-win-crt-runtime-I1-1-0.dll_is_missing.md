---
title: Api-ms-win-crt-runtime-I1-1-0.dll is missing
permalink: /Api-ms-win-crt-runtime-I1-1-0.dll_is_missing/
---

After installing and starting the [GeoDMS](/GeoDMS "wikilink"), the
following error may occur:

[File: KB2999226.png](/File:_KB2999226.png "wikilink")

Cause: GeoDms uses an older version of GDAL, which uses Visual C Runtime
version 1.0, which may not be installed on newer versions of Windows
especially when few other programs are installed.

## solution

See
<https://docs.microsoft.com/en-US/cpp/windows/latest-supported-vc-redist?view=msvc-160>
for more info and redistributables for CRT x64.