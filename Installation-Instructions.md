Before Installing, make sure your system meets the [[System Requirements]].

Installing a GeoDMS application is performed in two steps:

1.  Download and install the GeoDMS software.
2.  Obtain and organise the project specific (original) configuration, data and documentation.

## Download and install the GeoDMS software

To install the GeoDMS (GUI and dll's) see the [releases page](https://github.com/ObjectVision/GeoDMS/releases).

The recent versions of the GeoDMS are 64 bits applications, built for Windows 10 and later and are no longer available for the 32 bits process model. For running the GeoDMS on Linux, see [[GeoDMS on Linux|GeoDMS-on-Linux]].

After downloading, activate the setup program and follow the instructions. The software will be installed by default in a %ProgramFiles%/ObjectVision/GeoDMS\<*versionnr*\> directory. The setups are code-signed to keep virus scanners from blocking the download/installation, see [[Certificate]].

### Unattended installation

The Windows setups are standard [NSIS](https://nsis.sourceforge.io/) installers, so they can be installed without dialogs from a script: run `GeoDms<version>.<flavour>-Setup-x64.exe /S` from an elevated (administrator) shell. The default target is `%ProgramFiles%\ObjectVision\GeoDms<version>.<flavour>`; an alternative target is given with `/D=<dir>` as the **last** argument, unquoted even when the path contains spaces (an NSIS convention). The `uninstaller.exe` in the installation directory accepts `/S` as well. A script should verify the Authenticode signature before installing (`Get-AuthenticodeSignature` in PowerShell should report the publisher **Object Vision B.V.**). This is the installation path for CI runs and for coding agents driving [[GeoDMSRun]], see the [[AI skills|GeoDMS-AI-skills]].

### Python binding

**Since GeoDMS 20.18.0**, the regular Windows `.m` and `.c` build flavours provide ABI-tagged Python extensions for 64-bit **CPython 3.12, 3.13, and 3.14**:

- `geodms.cp312-win_amd64.pyd`
- `geodms.cp313-win_amd64.pyd`
- `geodms.cp314-win_amd64.pyd`

Install one of these CPython versions separately and add the GeoDMS installation directory to Python's module and DLL search paths before importing `geodms`. Python automatically selects the file matching the running interpreter. Python supplies its own runtime; the GeoDMS setup deliberately does not install `python3*.dll`.

Each regular extension uses the current GDAL, PROJ, and GEOS DLLs shipped in the same GeoDMS directory. A Python process which also imports a different GDAL build from QGIS, OSGeo4W, `osgeo`, `rasterio`, or another distribution is not safe: Windows resolves the common `gdal.dll` name process-wide. GeoDMS refuses the import when a `gdal.dll` from another directory was loaded first, but it cannot make the reverse import order safe. Use matching GDAL builds or run the two stacks in separate processes.

For GLOBIO, install the separate **`.g` flavour** (`GeoDms<version>.g-Setup-x64.exe`). It provides `geodms.cp39-win_amd64.pyd` and is built against the exact GLOBIO environment: **CPython 3.9.18, GDAL 3.1.4, PROJ 8.0.1, and GEOS 3.9.1**. The setup carries the matching `gdal301.dll` dependency closure, so `osgeo` and `geodms` can be imported in either order inside that exact environment. A differently built `gdal301.dll` is rejected even if its version number happens to match.

The Linux setup currently does not ship the `geodms` Python extension. Its `python3` package dependency is for the supplied command-line utilities, not a promise of Python-binding ABI compatibility.

## Obtain and organise the project specific (original) configuration, data and documentation

The project specific files can be obtained from an archive file, e.g. zip or rar. Extract all files from the archive file, including the directory structure, in a free to choose base directory for your project. This directory is called the project directory. The source for the project specific files can also be our or any (git or svn) server. In that case a git or svn client such as [Tortoise](http://tortoisesvn.net/downloads.html) can be used to
download a specific version of these project files.

After extracting and/or downloading, the project directory consists of subdirectories with the configuration, the data and the documentation files. Temporary calculation results and exports are stored in subdirectories of the localDataProjDir. For more information on these directories, see
[[Folders and Placeholders]].

## Performance Configuration

Telling MS Windows what to do and not to do with SourceData and LocalData can make a significant difference in performance.

<details><summary>read more</summary>

MsMpEng.exe and other virus protection programs are known to scan intermediate data files stored in LocalData and therewith spending more CPU time than the GeoDMS that produced them and sometimes even cause data-missing errors by quarantining data files during a calculation process.

SourceData, such as _C:\SourceData_

-   Activate Disk Compression by View Folder Properties->Advanced Attributes and check "Compress contents to save disk space".
-   Disable Indexing service by View Folder Properties->Advanced Attributes and clear "Allow files in this folder to have contents indexed ... "

LocalData folders, such as _C:\LocalData_

-   Exclude from Indexing service(s): View Folder Properties->Advanced Attributes and clear "Allow files in this folder to have contents indexed ... "

<!-- -->

-   Exclude from virus scanners, such as in Settings-> Update & Security -> Virus and threat protection->Virus and threat protection settings->Exclusions->Add C:\\LocalData.

To avoid memory allocation errors during calculations, set the initial size of the Pagefiles to a substantial amount, such as 2x available RAM.
- Windows 10:
  -   Windows Settings->System->About (in left menu)->Advanced system settings (in right menu)->Tab Advanced -> click on \[Settings...\]
    under "Performance" -> Tab Advanced -> click on \[Change...\] under "Virtual memory", select any fast drive (preferably a SSD) and
    select Custom size with a large Initial size
- Windows 11:
  -   Go to Windows Settings, search for 'Advanced system settings' -> click on 'view advanced system settings'. This should open System properties. There, go to the tab Advanced -> click on \[Settings...\]
    under "Performance" -> Tab Advanced -> click on \[Change...\] under "Virtual memory", select any fast drive (preferably a SSD) and
    select Custom size with a large Initial size

</details>

## Installation Issues

### missing dlls

After installing and starting the GeoDMS, errors relating to missing dlls may occur, see: [[Known Issues]].
