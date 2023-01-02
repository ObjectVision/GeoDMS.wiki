---
title: Compiling the GeoDMS c++ code
permalink: /Compiling_the_GeoDMS_c++_code/
---

## introduction

This page describes how to compile GeoDmsRun.exe from source on Windows.
The process is bound to change through an ongoing effort to make the
source code more accessible to the open source community. Compilation is
performed using Microsoft Visual Studio (2022) which can be downloaded
[here](https://visualstudio.microsoft.com/vs/community/). Make sure to
also install the latest versions of additional components: C++ MFC and
C++ ATL. This document is written as a chronological guide.

## Clone GeoDMS from Github

Clone GeoDMS from the [Github
repository](https://github.com/MaartenHilferink/GeoDMS).

## setting up external dependencies

###### vcpkg: openssl, gdal and boost

Dependencies are easily installed using the [open-source package manager
vcpkg](https://vcpkg.io/en/index.html). Open a Developer Command Prompt,
cd to the desired location for vcpkg and use the following commands to
install and integrate vcpkg into Microsoft Visual Studio (2022):

`git clone https://github.com/Microsoft/vcpkg`
`cd vcpkg`
`bootstrap-vcpkg.bat`
`vcpkg integrate install`

The last command is optional, but recommended for user-wide integration.
TODO: add vcpkg paths

Now vcpkg is installed the following three commands will install
necessary GeoDMS dependencies: openssl (https requests for wms
background layers), gdal and boost.

In case multiple Microsoft Visual Studio versions are installed, you can
open a Developer Command Prompt from the Microsoft Visual Studio (2022)
menu in Tools>\>Command line>\>Developer Command Prompt to ensure vcpkg
is hooked to the right environment, and, assuming you build for x64:

`set VCPKG_DEFAULT_TRIPLET=x64-windows`

`vcpkg install openssl-windows --triplet x64-windows`
`vcpkg install sqlite3[rtree] --triplet x64-windows`
`vcpkg install gdal --triplet x64-windows`
`vcpkg install boost --triplet x64-windows`
`vcpkg install boost-locale --triplet x64-windows`
`vcpkg install ms-gsl --triplet x64-windows`

The vcpkg triplet you use may vary depending on the platform specifics.

Make sure to restart Microsoft Visual Studio (2022) for changes to take
effect. To update further down the line use git pull from within the
vcpkg folder and ./vcpkg update or ./vcpkg upgrade.

Known issues:

-   Error: Building package atlmfc:x64-windows failed with: BUILD_FAILED
    -> Solution: <https://github.com/microsoft/vcpkg/issues/4257>

#### Intel IPP

Download the Intel® oneAPI Base Toolkit
[here](https://www.intel.com/content/www/us/en/developer/tools/oneapi/base-toolkit-download.html).
From setup select the latest Integrated Performance Primitives (IPP)
library. Open the Microsoft Visual Studio (2022) project file located in
/geo/dll/GeoDLL.vcxproj and set the IPP paths on lines 49, 55 and 59.

#### GeoDMSGui (experimental)

Additional to the above dependencies, for building the imGui based new
GeoDmsGUI executable (still under development):

` vcpkg install imgui[docking-experimental] --triplet x64-windows`
` vcpkg install glfw3 --triplet x64-windows  `
` vcpkg install opengl --triplet x64-windows  `
` vcpkg install stb --triplet x64-windows`
` vcpkg install glew --triplet x64-windows`

## building the GeoDMS DLLs

Open the solution file "geodms/trunk/all15.sln" in Microsoft Visual
Studio (2022). You see that GeoDMS consists of various projects from
which we will create .dll files. There are four build configurations: a
Release and Debug version in both x64 and Win32. Use ctrl-shift-b to
build the whole solution, or alternatively follow these steps as roadmap
to build GeoDmsRun.exe:

1.  Build: Rtc (Runtime Core Library)
2.  Build: Sym (configuration syntax parser and producer of an internal
    representation of a model and its calculation rules.)
3.  Build: Tic (Tree Item Classes, Data Items and Units and related
    services.)
4.  Build: Stx (configuration syntax parser and producer of an internal
    representation of a model and its calculation rules.)
5.  Build: StgImpl (Storage Implementations, including native .shp and
    .dbf management, the TIFF lib, and ODBC connection management.)
6.  Build: Stg (Storage Managers, providing a generic interface to
    StgImpl and GDAL)
7.  Build: Clc1 (implementation of common operators)
8.  Build: Stg2 (Storage Managers, providing a generic interface to
    StgImpl and GDAL2)
9.  Build: Clc2 (implementation of common operators)
10. Build: Geo (implementation of geometric and network operators, such
    as Dijkstra functions, raster convolution, polygon and arc
    operations)
11. Build: Shv (Viewer Components (TableViewer, MapViewer) and related
    Carets, and Graphic Components.)
12. And finally build: GeoDmsRun

All build products will be placed in the geodms/trunk/bin folder
depending on the chosen build configuration, for instance the
"GeoDmsRun.exe" file may reside in the: geodms/trunk/bin/Release/x64
folder.