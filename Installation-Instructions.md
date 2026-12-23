Before Installing, make sure your system meets the [[System Requirements]].

Installing a GeoDMS application is performed in two steps:

1.  Download and install the GeoDMS software.
2.  Obtain and organise the project specific (original) configuration, data and documentation.

## Download and install the GeoDMS software

To install the GeoDMS (GUI and dll's) see the [releases page](https://github.com/ObjectVision/GeoDMS/releases).

The GeoDMS is a 64-bit application, built for Windows 10 and later; there is no version for the 32-bit process model. For running the GeoDMS on Linux, see [[GeoDMS on Linux|GeoDMS-on-Linux]].

After downloading, activate the setup program and follow the instructions. The software will be installed by default in a %ProgramFiles%/ObjectVision/GeoDMS\<*versionnr*\> directory. The setups are code-signed to keep virus scanners from blocking the download/installation, see [[Certificate]].

### Unattended installation

The Windows setups are standard [NSIS](https://nsis.sourceforge.io/) installers, so they can be installed without dialogs from a script: run `GeoDms<version>.<flavour>-Setup-x64.exe /S` from an elevated (administrator) shell. The default target is `%ProgramFiles%\ObjectVision\GeoDms<version>.<flavour>`; an alternative target is given with `/D=<dir>` as the **last** argument, unquoted even when the path contains spaces (an NSIS convention). The `uninstaller.exe` in the installation directory accepts `/S` as well. A script should verify the Authenticode signature before installing (`Get-AuthenticodeSignature` in PowerShell should report the publisher **Object Vision B.V.**). This is the installation path for CI runs and for coding agents driving [[GeoDMSRun]], see the [[AI skills|GeoDMS-AI-skills]].

### Python packages and the MCP server

Three packages on [PyPI](https://pypi.org/) make GeoDMS available to Python and to AI agents. Each has the version number of the GeoDMS release it belongs to, and PyPI has the full releases only. The packages are wheels: pip downloads a file that is already built and compiles nothing. The wheels of a release are also among the assets on its [release page](https://github.com/ObjectVision/GeoDMS/releases).

| Package | Install | What it gives | Needs a GeoDMS setup |
|---|---|---|---|
| [geodms](https://pypi.org/project/geodms/) | `pip install geodms` | the `geodms` module with the engine, for CPython 3.12, 3.13 and 3.14 on 64-bit Windows and on 64-bit Linux with glibc 2.39 or newer | no |
| [geodms-globio](https://pypi.org/project/geodms-globio/) | `pip install geodms-globio` | the same module for the GLOBIO environment, for CPython 3.9 on 64-bit Windows | no |
| [geodms-mcp](https://pypi.org/project/geodms-mcp/) | `pip install geodms-mcp==<version>` | a server through which an AI agent, such as Claude Code, works with GeoDMS configurations | yes, of the same version |

The packages do not contain the GeoDMS GUI or `GeoDmsRun`; those come with the setup. [[Python bindings|Python-bindings]] describes the module, and [[GeoDMS MCP server|GeoDMS-MCP-server]] the server and how to connect it to an agent.

The Windows and Linux setups contain the `geodms` module as well, for a script that has to run the engine of an installed GeoDMS. [Python bindings](Python-bindings#from-a-geodms-setup) says how Python finds it there and what to do when the same process uses another GDAL. The setups do not install Python itself.

For GLOBIO, install the separate **`.g` flavour** (`GeoDms<version>.g-Setup-x64.exe`). It provides `geodms.cp39-win_amd64.pyd` and is built against the exact GLOBIO environment: **CPython 3.9.18, GDAL 3.1.4, PROJ 8.0.1, and GEOS 3.9.1**. The setup carries the matching `gdal301.dll` dependency closure, so `osgeo` and `geodms` can be imported in either order inside that exact environment. A differently built `gdal301.dll` is rejected even if its version number happens to match.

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
