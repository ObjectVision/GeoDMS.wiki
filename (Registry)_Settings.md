---
title: (Registry) Settings
permalink: /(Registry)_Settings/
---

The [GeoDMS](/GeoDMS "wikilink") stores settings, in use for multiple
projects, in the Window Registry. In earlier versions of the
[GeoDMS](/GeoDMS "wikilink") these settings were also partly stored in a
[config.ini](/config.ini "wikilink") file.

The settings are in use for all projects and installed
[GeoDMS](/GeoDMS "wikilink") versions on your local machine.

## registry path

The path for most of the settings in the registry is:
Computer\\HKEY_CURRENT_USER\\Software\\ObjectVision\\*%ComputerName%*\\GeoDMS.
This means the settings are user and machine specific. Only the set of
recent files is located in:
Computer\\HKEY_CURRENT_USER\\Software\\ObjectVision\\DMS\\RecentFiles

In earlier versions settings were also stored in
Computer\\HKEY_CURRENT_USER\\Software\\ObjectVision\\DMS. You might find
some settings here, but new [GeoDMS](/GeoDMS "wikilink") versions do not
use these anymore.

## settings

-   **DmsEditor**: path to the [Configuration File
    Editor](/Configuration_File_Editor "wikilink"). This path can be
    set/edited with the [GUI](/GeoDMS_GUI "wikilink"), Tools > Options >
    General Settings > External programs > DMS editor.
-   **ErrBoxHeight**: the height of the last size of the error box. The
    size of the Error dialog can be changed from the control in the the
    right corner, this size is stored.
-   **ErrBoxWidth**: the width of the last size of the error box. The
    size of the Error dialog can be changed from the control in the the
    right corner, this size is stored.
-   **FuncList**: an url referring to where the list of operators and
    functions can be found (default:
    <http://www.objectvision.nl/geodms/operators-a-functions>). The url
    is activated with the [GUI](/GeoDMS_GUI "wikilink"), Help > Index
    menu.
-   **GeneralUrl**: an url referring to root file of the GeoDMS
    documentation (default: <http://www.objectvision.nl/geodms>),
    currently not in use.
-   **HelpFileUrl**: an url referring to the root file for the help
    documentation (default: <http://www.objectvision.nl/geodms>). The
    url is activated with the [GUI](/GeoDMS_GUI "wikilink"), Help >
    Online menu.
-   **LastConfigFile**: the path to the last opened configuration, a new
    GeoDMS applicatiion starts with this last opened configuration. Open
    another configuration with the [GUI](/GeoDMS_GUI "wikilink"), File >
    Open configuration dialog to open a new configuration.
-   **LocalDataDir**: the path to the
    [LocalDataDir](/LocalDataDir "wikilink"), where the
    [CalcCache](/CalcCache "wikilink") and temporary results are stored.
    This path can be set/edited with the [GUI](/GeoDMS_GUI "wikilink"),
    Tools > Options > General Settings > LocalDataDir.
-   **MemoryFlushThreshold**: a percentage used to indicate the size of
    the internal ram memory that might be used before data is flushed to
    disk.The percentage can be set/edited with the
    [GUI](/GeoDMS_GUI "wikilink"), Tools > Options > Current
    configuration > Treshold for Memory Flushing wait procedure. It is
    advised to keep this setting to it's default value.
-   **SourceDataDir**: the path to the
    [SourceDataDir](/SourceDataDir "wikilink"), where source data for
    one or more projects are stored. This path can be set/edited with
    the [GUI](/GeoDMS_GUI "wikilink"), Tools > Options > General
    Settings > SourceDataDir.
-   **SatusFlags**: a value indicating multiple status flags (e.g. if
    parallel processing is in use). These settings can be set/edited
    with the [GUI](/GeoDMS_GUI "wikilink"), Tools > Options > General
    Settings > User modes.
-   **SwapfileMinSize**: data items may be stored in the
    [CalcCache](/CalcCache "wikilink") if they apply to certain
    conditions. One of the conditions is the minimum data size, which
    can be set/edited with the [GUI](/GeoDMS_GUI "wikilink"), Tools >
    Options > Current configuration > Minimum size for DataItem specific
    swapfiles in CalcCache.

<!-- -->

-   **RecentFiles**: the set of recently opened configuration files.


Multiple other entries might be stored in the registry. These are
configuration settings from a specific configuration that can be used in
other projects as well. Use the following syntax to configure such
settings:

[`container`](/container "wikilink")` ConfigSettings `
`{`
`   `[`container`](/container "wikilink")` Overridable `
`   {`
`      `[`parameter`](/parameter "wikilink")<string>` CBSDir: [ '%sourceDataDir%/CBS' ];`
`   }`
`}`

The values for these settings can be edited with the
[GUI](/GeoDMS_GUI "wikilink"), Tools \> Options \> Tab: Configuration