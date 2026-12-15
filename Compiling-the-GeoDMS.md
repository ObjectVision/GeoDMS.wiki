This page describes how to compile GeoDms from source on Windows 11 and up. The process is bound to change through an ongoing effort to make the source code more accessible to the open-source community. This document is written as a chronological guide. Are you stuck or encounter incomplete information? Feel free to open an [issue](https://github.com/ObjectVision/GeoDMS/issues)! 

> The compiler toolset, vcpkg baseline and Qt version below are pinned per release; where they differ from what this page says, the files in the repository that pin them are authoritative.

## Install Microsoft Visual Studio Community edition
Our recommended compilation platform is Microsoft Visual Studio 2026 Community edition, which can be downloaded [here](https://visualstudio.microsoft.com/vs/community/). Make sure the "Desktop development with C++" workload is installed:

<img width="889" height="414" alt="image" src="https://github.com/user-attachments/assets/48303cdf-c38f-4be6-a452-7c090f4721b8" />

_Note: the exact layout of the Visual Studio Installer may differ from the screenshot above depending on your version._

### Compiler toolset (pinned — read this)

GeoDMS pins the C++ toolset in `Directory.Build.props` (and in the CMake presets) so that every developer and CI machine builds with an identical compiler:

| Setting | Value | Where |
|---------|-------|-------|
| Platform toolset | `v145` (Visual Studio 2026 / MSVC 18) | `Directory.Build.props` → `PlatformToolset` |
| MSVC compiler version | `14.50.35717` | `Directory.Build.props` → `VCToolsVersion` |
| vcpkg triplet | `x64-windows-v145` | `CMakePresets.json` / `vcpkg-triplets\` |

The pin to **14.50** is deliberate: MSVC **14.51.x** miscompiles GEOS (it elides a null-check in `KdTree::queryNodePoint`, causing access violations and silently wrong results in polygon buffer / snap-rounding). Until Microsoft fixes this, the build must not pick up 14.51.

Because the version is pinned, you must have the matching **MSVC v145 (14.50.35717)** toolset installed. In the Visual Studio Installer, under *Individual components*, make sure the **MSVC v145 - VS 2026 C++ x64/x86 build tools (14.50)** component is selected (alongside whatever latest version VS installs by default). Both the VS solution and the CMake presets request this exact version automatically, so there are no per-machine project changes to make — but the toolset has to be present.

If Visual Studio is already installed (possibly without any C++ support), you can add the workload and the pinned toolset from an elevated command prompt in one step:

```
"C:\Program Files (x86)\Microsoft Visual Studio\Installer\setup.exe" modify ^
  --installPath "C:\Program Files\Microsoft Visual Studio\18\Community" ^
  --add Microsoft.VisualStudio.Workload.NativeDesktop --includeRecommended ^
  --add Microsoft.VisualStudio.Component.VC.14.50.18.0.x86.x64 --passive --norestart
```

Check the result: `C:\Program Files\Microsoft Visual Studio\18\Community\VC\Tools\MSVC` must contain a folder `14.50.35717`. If it does not, the build fails with an error that the requested toolset version cannot be found.

## Install Python 3.12, 3.13 and 3.14

The solution builds the Python binding (project `PyDms`) for every CPython version in `python/PythonVersions.txt` (currently `3.12;3.13;3.14`), so all of them must be installed **before the first build**, also when you only need the engine. The python.org installers (or `winget install Python.Python.3.12`, `…3.13`, `…3.14`) include the required `include\Python.h` and `libs\python3XY.lib`.

Then tell the build where they are, with one user environment variable per version, e.g. for a per-user install:

```
setx PYTHON312_ROOT "%LOCALAPPDATA%\Programs\Python\Python312"
setx PYTHON313_ROOT "%LOCALAPPDATA%\Programs\Python\Python313"
setx PYTHON314_ROOT "%LOCALAPPDATA%\Programs\Python\Python314"
```

Restart Visual Studio (or open a new terminal) afterwards, so that it sees the new variables. See [Python bindings](#python-bindings) below for the details.


## Get the GeoDMS source code

Clone GeoDMS from the [GitHub repository](https://github.com/ObjectVision/GeoDMS) using:

```
git clone --recurse-submodules https://github.com/ObjectVision/GeoDMS.git
```

This checks out the `main` branch. GeoDMS includes vcpkg as a git submodule (see below); `--recurse-submodules` fetches it during the clone. If you already cloned without it, the build scripts will initialise the submodule for you on first build, or you can run `git submodule update --init vcpkg` yourself.

## Setting up external dependencies (vcpkg)

All C++ dependencies (Boost, CGAL, GDAL, GEOS, PROJ, fftw3, OpenSSL, pybind11, and others) are declared in `vcpkg.json` at the root of the repository and are built automatically the first time you compile — no manual package installation is required.

GeoDMS uses **its own in-repo copy of [vcpkg](https://vcpkg.io)**, included as a git submodule at `./vcpkg` and pinned to the exact baseline commit the ports were tested against (see `vcpkg-configuration.json`). This is intentional: the vcpkg bundled with Visual Studio is read-only and lags the baseline, which breaks some ports (e.g. libffi/mpfr autotools builds). The in-repo vcpkg is **provisioned for you automatically** — there is nothing to install or integrate by hand:

* For **MSBuild / the Visual Studio solution**, `tools/ensure-vcpkg.ps1` (run from the build) checks out and bootstraps the submodule, and `Directory.Build.props` / `Directory.Build.targets` import vcpkg's MSBuild integration directly from `./vcpkg` (via `$(VcpkgRoot)`).
* For **CMake**, `tools/vcpkg-toolchain.cmake` (referenced by every preset in `CMakePresets.json`) performs the same checkout/bootstrap before chaining to vcpkg's real toolchain.

So the only thing a developer needs to do is **open `all22.sln` or run a CMake configure**: vcpkg then builds all dependencies into the shared `vcpkg_installed/` folder at the repo root on first run. Expect the first build (dependencies plus engine) to take roughly an hour on a recent 16-core machine; later builds reuse `vcpkg_installed/`.

**Do NOT:**

* run `vcpkg integrate install`. The integration is project-local on purpose. A machine-wide integration records one absolute vcpkg path in `%LOCALAPPDATA%\vcpkg\vcpkg.path.txt`, and uninstalling the Visual Studio it pointed at silently breaks every build (`Cannot open boost/format.hpp`, unresolved `boost_locale`, …). If you hit such errors, check the two imports in `Directory.Build.props`/`.targets` and that `./vcpkg/vcpkg.exe` is bootstrapped — do **not** "fix" it with `integrate install`.
* clone or bootstrap a separate vcpkg, or point `VCPKG_ROOT` at one. That bypasses the pinned submodule and its baseline. The in-repo `./vcpkg` is the only supported copy.
* run `vcpkg install <pkg>` by hand. Every package is declared in `vcpkg.json` and resolved from there.

> **Note:** if your Windows username contains spaces, vcpkg may fail to build the Python bindings. See [this guide](https://github.com/ObjectVision/GeoDMS/wiki/Change-windows-username) for how to change it.

---

## Install the QT Gui framework (Optional for GeoDMSGuiQt)

* Make sure you have created a Qt account [here](https://login.qt.io/register), as this is required during the installation process.
* Download and install Qt **6.11.1** (the version the GeoDMS solution is currently pinned to) using the [Qt installer](https://www.qt.io/download-qt-installer-oss). You can deselect all components except `MSVC 2022 64-bit` in the Qt/Qt 6.11.1 folder. No additional Build Tools under the Build Tools tab are required.

![image](https://github.com/user-attachments/assets/e2562cdd-4ee2-4bdf-b77b-72d5b7591306)

* In Visual Studio, install the `Qt Visual Studio Tools` extension via Extensions > Manage Extensions and search for Qt Visual Studio Tools. Click Install and close Visual Studio to start the extension installation.

![image](https://github.com/user-attachments/assets/491e84e5-76e4-43b1-bb5f-7ffc60ea21e7)

* Restart Visual Studio. Then add the installed Qt version via Tools > Options > Qt > Qt Versions. Click Add and navigate to `qmake.exe`, e.g. `C:\Qt\6.11.1\msvc2022_64\bin\qmake.exe`:

<img width="712" height="481" alt="image" src="https://github.com/user-attachments/assets/340f7cdc-ec9b-43da-b090-3940f1bfb4e5" />

* Open the GeoDMS solution file `all22.sln` in Visual Studio.
* In the Solution Explorer, right-click GeoDmsGuiQt > Properties > Qt Project Settings, and set the Qt Installation field to the Qt version added in the previous step.

![image](https://github.com/ObjectVision/GeoDMS/assets/96182097/257e5aaf-9d30-4c28-8a3f-07fae0f25be4)

* Run `tools\patch-qtdeploy-targets.ps1` once after installing or updating the extension. The windeployqt of Qt 6.11 prints lines that the QtDeploy step of the extension reads as file names, which stops the build of GeoDmsGuiQt with MSB4023; the script patches `qtdeploy.targets` so that those lines are skipped. The batch scripts run it before every build.

The extension installs only in the Visual Studio versions listed in its manifest. If your Visual Studio is outside that range, the build can still use the part of the extension that it needs, `QtMsBuild`, set up by hand:

* Download the extension (for example `qt-vsaddin-msvc2022-x64-3.5.0.vsix`) from [download.qt.io/official_releases/vsaddin](https://download.qt.io/official_releases/vsaddin/). A `.vsix` file is a zip file: copy its folder `QtMSBuild` to `%LOCALAPPDATA%\QtMsBuild` and name that folder in the user environment variable `QtMsBuild`.
* Register the Qt installation under the name that the projects use as their Qt Installation, `6.11.1_msvc2022_64`.
* Run `tools\patch-qtdeploy-targets.ps1`, as above.

```
setx QtMsBuild "%LOCALAPPDATA%\QtMsBuild"
reg add HKCU\Software\QtProject\QtVsTools\Versions\6.11.1_msvc2022_64 /v InstallDir /d C:\Qt\6.11.1\msvc2022_64 /f
reg add HKCU\Software\QtProject\QtVsTools\Versions /v DefaultQtVersion /d 6.11.1_msvc2022_64 /f
```


## Building GeoDMS

* Open the solution file `all22.sln` in Visual Studio. The Solution Explorer shows the various projects that make up GeoDMS, from which `.dll` files will be created.
* We recommend using *Release* mode and *x64* for an initial build, which can be configured in the toolbar below the Build / Debug / Test menu:

<img width="458" height="85" alt="image" src="https://github.com/user-attachments/assets/2c128786-e2a7-4e4f-baed-0357b254e7d6" />

* Right-click GeoDmsGuiQt in the Solution Explorer and click "Set as Startup Project". To build GeoDmsGuiQt, go to Build > Build Solution or use the hotkey Ctrl+Shift+B.

* Alternatively, you can build each component individually by right-clicking it in the Solution Explorer and selecting Build, in the order below (each layer builds only on the layers above it):

Rtc includes the symbolic layer (Sym) and the tree item classes (Tic), with their sources under `rtc\dll\src\sym` and `rtc\dll\src\tic`; there are no separate `DmSym` or `DmTic` projects.

| DLL | Name | Responsibility |
|-----|------|----------------|
| Rtc | **R**un-**t**ime **C**ore | Foundation library: value types, pointers, memory management, serialization and geometry primitives; the LISP-style expression trees (`LispRef`), the expression parser and the rewrite rules; and the core data model (`TreeItem`, `AbstrUnit`, `AbstrDataItem` and related unit / data-item / tree services). Depends on nothing else. |
| Stx | **S**yn**t**a**x** | Configuration syntax parser; reads `.dms` files and produces the internal representation of a model and its calculation rules. |
| Stg | **St**ora**g**e | Storage Managers: a generic interface to GDAL, Proj and native implementations (`.shp`, `.dbf`, TIFF, ODBC connections). |
| Clc | **C**a**lc**ulation | Implementation of the common operators and the calculation engine. |
| Geo | **Geo**metry | Geometric and network operators: Dijkstra functions, raster convolution, polygon and arc operations. |
| Shv | **Sh**eet **V**isual | Viewer components: TableViewer, MapViewer, and the related Carets and Graphic Components. |

Finally, build the executables: `GeoDmsRun.exe` (command line) and `GeoDmsGuiQt.exe` (Qt GUI).

Depending on the chosen build configuration, all build products will be placed in the `bin` folder, for instance `geodms/bin/Release/x64`.

The version number is not generated: it is kept by hand in `rtc\dll\src\RtcVersionNumbers.h`, and the build creates the missing `buildstamp.h` itself. You do not need to run `GeoDmsVersion.cmd` before building in Visual Studio; it is only used by the batch scripts to read the version back out.

### Building from the command line (without Qt)

The engine, `GeoDmsRun.exe` and the Python binding do not need Qt. To build only those, e.g. on a fresh machine before Qt is installed, run from a *Developer PowerShell for VS 2026* in the repository root:

```
msbuild all22.sln /t:GeoDmsRun /t:PyDms /p:Configuration=Release /p:Platform=x64 /m
```

Check the result in `bin\Release\x64`:

```
cd bin\Release\x64
py -3.14 -c "from geodms import version; print(version())"
```

The warnings MSB4011 (`GetGlobalProperties.task cannot be imported again`) and MSB8028 (`intermediate directory … PyDms.cp3.1x contains files shared from another project`) are known and harmless, and so is `'pwsh.exe' is not recognized` from the applocal step of vcpkg when PowerShell 7 is not installed: vcpkg then uses Windows PowerShell.

---

## Building with CMake (Windows)

As an alternative to the solution file, GeoDMS can be built with CMake using the presets defined in `CMakePresets.json`. This produces the same binaries and is required for the Linux build.

**Prerequisites** (in addition to Visual Studio and Qt described above):
- CMake 3.25 or later — use the one bundled with Visual Studio 2026 at `C:\Program Files\Microsoft Visual Studio\2026\Community\Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin\cmake.exe`, or add it to your `PATH`

**Configure and build:**

```bat
cmake --preset windows-x64-release ^
      -DCMAKE_PREFIX_PATH="C:/Qt/6.11.1/msvc2022_64"
cmake --build --preset windows-x64-release --parallel 4
```

You do **not** need to set `VCPKG_ROOT`: the preset's toolchain file (`tools/vcpkg-toolchain.cmake`) provisions and points at the in-repo `./vcpkg` submodule automatically. The preset also pins the generator (`Visual Studio 18 2026`), the toolset (`version=14.50.35717,host=x64`) and the triplet (`x64-windows-v145`).

Output is placed in `build\windows-x64-release\bin\`. The Python binding `geodms.pyd`, Qt plugins, and all vcpkg DLLs are deployed there automatically.

For a debug build replace `windows-x64-release` with `windows-x64-debug` in both commands.

**Creating the Windows installer** after a successful release build:

```bat
call GeoDmsVersion.cmd
set GeoDmsVersion=%DMS_VERSION_MAJOR%.%DMS_VERSION_MINOR%.%DMS_VERSION_PATCH%
"C:\Program Files (x86)\NSIS\makensis.exe" nsi\DmsSetupScriptX64-cmake.nsi
```

The unsigned installer is written to `distr\GeoDms<ver>-Setup-x64-cmake.exe`. Sign it with `signtool.exe` as described in `batch\BuildSignAndCreateSetup.bat`.

---

## Building on Linux

GeoDMS can be compiled natively on Linux (tested on Ubuntu 24.04) or inside WSL2 on Windows. The CMake build is the only supported method on Linux.

### Install build dependencies

```bash
sudo apt update
sudo apt install -y \
    build-essential ninja-build cmake git curl zip unzip tar pkg-config \
    libgl1-mesa-dev libglu1-mesa-dev \
    qt6-base-dev qt6-tools-dev libqt6svg6-dev \
    libxcb-xinerama0-dev libxcb-icccm4-dev libxcb-image0-dev \
    libxcb-keysyms1-dev libxcb-randr0-dev libxcb-render-util0-dev \
    libxcb-xkb-dev libxkbcommon-x11-dev \
    unixodbc-dev
```

`unixodbc-dev` holds the headers of unixODBC, which the ODBC storage manager in Stg is built against.

The Python binding needs the headers of CPython 3.12, 3.13 and 3.14. Ubuntu 24.04 has 3.12; the other two come from the deadsnakes PPA. The `-venv` packages are used by `tools/make-and-test-wheels.sh`, which tests the wheels:

```bash
sudo add-apt-repository -y ppa:deadsnakes/ppa
sudo apt install -y python3.12-dev python3.12-venv python3.13-dev python3.13-venv python3.14-dev python3.14-venv
```

### vcpkg

The remaining C++ dependencies (Boost, GDAL, GEOS, PROJ, etc.) come from the same in-repo `./vcpkg` submodule as on Windows. The Linux presets use `tools/vcpkg-toolchain.cmake` as well, which checks out and bootstraps the submodule on the first configure. Do **not** clone a separate vcpkg or set `VCPKG_ROOT` (see the vcpkg section above).

### Configure and build

> **Note:** build DmClc sequentially or with limited parallelism — it is memory-intensive and parallel builds may be killed by the OOM killer.

```bash
# Release build
cmake --preset linux-x64-release
cmake --build --preset linux-x64-release -j4

# Debug build (optional, run after release — not in parallel)
cmake --build --preset linux-x64-debug -j4
```

Both commands need to be run from the repository root. The first `cmake` invocation also downloads and builds all vcpkg dependencies, which takes some time on first run.

Output is placed in `build/linux-x64-release/bin/` (or `linux-x64-debug`).

### Creating the Linux package

Once the release build is complete, use the packaging script to produce a tarball, SHA-256 checksum, CMS signature, and optional `.deb`:

```bash
export GeoDmsVersion=$(awk '/#define DMS_VERSION_(MAJOR|MINOR|PATCH) /{v=v (v?".":"") $3} END{print v}' rtc/dll/src/RtcVersionNumbers.h)
bash nsi/CreateLinuxSetup.sh
```

Output goes to `distr/`. Signing requires a hardware token to be present on the build machine (the script prompts for the token PIN via a Windows dialog when run from WSL2; signing is skipped gracefully when the token is unavailable).

---

## Python bindings

The Python binding is the module `geodms`, built once for each CPython version in `python/PythonVersions.txt` (3.12, 3.13 and 3.14; the GLOBIO build uses `python/PythonVersionsGlobio.txt`, which holds 3.9). The Visual Studio solution and the CMake presets build it with the rest of the engine, next to the engine libraries: on Windows as `geodms.cp3XY-win_amd64.pyd`, on Linux as `geodms.cpython-3XY-x86_64-linux-gnu.so`.

On Windows each version needs a CPython installation, named by the environment variable `PYTHON3XY_ROOT` (for example `PYTHON313_ROOT`), that holds `include\Python.h` and `libs\python3XY.lib`; `PYTHON3XY_INCLUDE_DIR` and `PYTHON3XY_LIBRARIES` can name those two folders instead. On Linux the module does not link libpython, so only the headers are needed, from the package `python3.XY-dev`; on Ubuntu 24.04 the versions 3.13 and 3.14 come from the deadsnakes PPA. `PYTHON3XY_INCLUDE_DIR` can name another folder that holds `Python.h`.

### GLOBIO flavour (`g`)

The GLOBIO build uses the same `all22.sln` with `/p:GeoDmsGlobio=true` (see `batch\BuildSignAndCreateSetupGlobio.bat`). It is pinned to a different compiler and Python, so it needs extra components that the normal build does not:

* toolset **v143, MSVC 14.36.32532** (Visual Studio Installer component `Microsoft.VisualStudio.Component.VC.14.36.17.6.x86.x64`), because a v145-built `Rtc.dll` cannot be loaded in the GLOBIO Python process;
* the GLOBIO Python 3.9 environment, named by the environment variable `GLOBIO_ENV_ROOT`; `tools\verify-globio-environment.ps1` checks it.

Its output goes to `bin_GLOBIO\Release\x64`.

The MSBuild of Visual Studio 2026 builds it once that component is installed. `batch\BuildGlobio.bat` and `batch\BuildSignAndCreateSetupGlobio.bat` call the MSBuild of Visual Studio 2022 by its full path, so on a machine with only Visual Studio 2026, run MSBuild yourself from a *Developer PowerShell for VS 2026*, with `GLOBIO_ENV_ROOT` set:

```
msbuild all22.sln -t:build -p:Configuration=Release -p:Platform=x64 -p:GeoDmsGlobio=true -m
```

Start that build from cmd or Windows PowerShell, not from PowerShell 7. The runtime deployment step, `tools\deploy-globio-runtime.ps1`, runs in Windows PowerShell; started from a process that descends from PowerShell 7, Windows PowerShell inherits the module paths of PowerShell 7, does not find `Get-FileHash`, and the step fails with MSB3073.

The GLOBIO packages come from an older vcpkg baseline than the normal build. Some MSYS2 packages that their ports download, such as `autoconf2.71` for `gmp`, are not on the MSYS2 mirrors, so a first GLOBIO build on a new machine stops at `gmp` with a failed download. Copy the folders `vc_downloads` (the downloaded sources) and `vc_archives` (the binary cache of vcpkg) from a machine that has built the GLOBIO flavour to the root of the repository; `DmsDef.props` points vcpkg at both.

`pybind11` is declared in `vcpkg.json` and built automatically with the other dependencies; do not `vcpkg install` it by hand (see the vcpkg section above).

To try the module, open a terminal in the build output folder, start `python` and evaluate the version function:

```
python
from geodms import version
version()
```

This returns a version string that depends on the build time and type:

![image](https://github.com/ObjectVision/GeoDMS/assets/96182097/549fd537-293a-42de-8152-c5f3d6f81067)

`python/tst/UnitTests.py` tests the module in `bin\Release\x64`, or in the folder named by the environment variable `GEODMS_PYDIR`.

### Wheels

The wheels on PyPI are made by `tools/make-wheels.py` from a build output folder:

| Flavour | Build output | PyPI project | Platform tag |
|---|---|---|---|
| `m` | `bin\Release\x64` | `geodms` | `win_amd64`, CPython 3.12 to 3.14 |
| `g` | `bin_GLOBIO\Release\x64` | `geodms-globio` | `win_amd64`, CPython 3.9 |
| `l` | `build/linux-x64-release/bin` | `geodms` | `manylinux_2_39_x86_64`, CPython 3.12 to 3.14 |

A wheel holds the module, the engine libraries with the libraries they need, the GDAL and PROJ resource files, and the licence texts. On Windows delvewheel gives the libraries it bundles names of their own. On Linux GDAL, PROJ and GEOS are linked into the engine libraries, and auditwheel adds unixODBC under a name of its own. The versions of these tools are pinned in `python/wheel-tools.txt`. A wheel over 100 MiB, the limit per file that PyPI sets for a project outside an organisation, stops the script.

`tools/make-and-test-wheels.ps1` (Windows, `-Flavour m` or `-Flavour g`) and `tools/make-and-test-wheels.sh` (Linux) make the wheels with that script, check them with `twine check --strict`, and install each one in a fresh venv, where `python/tst/UnitTests.py --installed` must pass; for the GLOBIO wheel `python/tst/GlobioCompatibility.py --installed` must pass as well, in both import orders. `batch\BuildSignAndCreateSetup.bat`, `batch\BuildSignAndCreateSetupGlobio.bat` and `batch\BuildSignAndCreateSetupLinux.bat` run them before packaging and leave the wheels in `distr\`. They are attached to the GitHub release with the setups, and the workflow `.github/workflows/pypi-upload.yml` uploads them to PyPI once the release is a full release. [[Python-bindings]] describes how to install and use them.
