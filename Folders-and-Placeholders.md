## folders

For a GeoDMS project folders (and subfolders) with the following content are relevant:

- installed [[Software]]
- project-specific configuration, data and documentation files
- project-specific (intermediate) results and exports.

## placeholders

In GeoDMS configurations placeholders with logical names like [[SourceDataDir]] and [[LocalDataDir]] are used for folders.

They make configurations clear and easily transferable to other locations/machines. It is advised to use these placeholders, although physical path names are also allowed.

All placeholders used in a storageName or as the second argument of the [[expand]] function, starting and ending with a % character will be expanded, e.g. [[StorageName]] = "%SourceDataDir%/brondata.csv".

The last column in the next table presents the expanded values for a project folder: _C:/prj/nl_later_.

Placeholder | Description | Default Value | Expanded Value (example)
:-|:-|:-|:-
%currDir% | The folder of the root configuration file that is opened. For shipped configurations, this is usually the cfg subfolder of the projDir |   | C:/prj/nl_later\cfg
%exeDir% | The folder in which the software is installed. | non-overridable | C:/Program Files/ObjectVision/GeoDMS
%programFiles32% | The folder that contains the (32-bit) programs, known as the value of %env:Program Files (x86)% or if that is empty (such as on 32-bit platforms): the value of %env:Program Files% (see %env:xxx% below). | non-overridable | c:/Program Files
%projDir% | The full name of the project-specific folder containing the (original) configuration, data and documentation folders. non-overridable | %currDir%\.. | C:/prj/nl_later
%projBase% | Parent of the projDir. non-overridable | %projDir%\.. | C:/prj
%configDir% | The directory in which the config.ini and a set of configuration files are located. By default this is a subfolder of the projDir with as name the project name. | %currDir%\%projName% | C:/prj/nl_later/cfg/nl_later
%dataDir% | The base folder containing the project-specific primary data files, often also organised in subfolders. | %sourceDataProjDir%\data | C:/prj/nl_later/data
%[localdatadir](localdatadir)% | The default base folder used for the project-specific localDataProjDirs. The local data folder is written to the Windows Registry (HKEY_CURRENT_USER/Software/ObjectVision/DMS). | C:/LocalData | C:/LocalData
%LocalDataProjDir% | The folder used for the project-specific (intermediate) results and exports. Views are exported to this folder unless otherwise configured in an ExportSettings container of a view definition. | %localDataDir%/%projName% | C:/LocalData/nl_later
%[sourcedatadir](sourcedatadir)% |   | c:/SourceData |  
%sourceDataProjDir% |   | %sourceDataDir%/%projName% |  
%DateTime% | Resolves %DateTime% placeholder to current time in local system time using the format: YYYY-m-D_H-M-S (available since GeoDMS 8.044) | non-overridable

When a configuration is opened, the GeoDMS considers the folder that contains the root configuration file as currDir. The physical paths for the other logical folders in the configuration are derived from this path but can be overruled by entries in the ConfigSettings container. 

> **The placeholder is `%currDir%`, not `%currentDir%`.** This page spelled it
> `%currentDir%` until August 2026; that spelling has never been a placeholder. A
> configuration that uses it is not rejected — it warns and writes to a literal
> `currentDir` folder, as described at the end of this page.
>
> `%currDir%` is also a different thing from the [[CurrentDir]] **operator**, which
> returns the process working directory. The GeoDMS GUI sets that to the folder of
> the configuration it loads, so there the two agree; GeoDmsRun does not, so under
> GeoDmsRun `CurrentDir()` returns whatever folder the run was started from while
> `%currDir%` still points at the configuration.

There are also other placeholders that refer to other parts of the execution environment and sometimes based on the context of usage:

| Placeholder           | Description   |
|:-----------------------|:---------------|
| **%projName%**        | folder name of %projName%|
| **%env:xxx%**         | is expanded to the value of the environment variable with the name xxx.|
| **%storageBaseName%** | is expanded to the base name of a storage (excluding the filename extension)|
| **%geoDmsVersion%**   ||
| **%osversion%**       ||
| **%username%**        ||
| **%computername%**    ||
| %XXX%                 | (for XXX not matching any of the above) if XXX is defined as parameter<string> in /ConfigSettings/Overridable, take the value of that parameter. If the user overrides that value in the GUI in Tools->Options->Config Settings, the override value is taken (which is stored as machine-specific registry setting under Software/ObjectVision/Overridable).|

If a placeholder matches nothing at all — not a name in the tables above, not an
`/ConfigSettings/Overridable` parameter, not a registry setting — expansion does **not**
fail. The GeoDMS writes a warning to the event log,

```
Unable to find placeholder: %XXX%.
```

and then uses the placeholder's own text as the value, so `%XXX%/file.fss` resolves to a
literal `XXX/file.fss` relative to the config directory. A misspelled placeholder therefore
shows up as data written to an unexpected folder rather than as an error, and the warning is
the thing to look for.

One placeholder was removed this way: **%calcCacheDir%** pointed at the CalcCache directory
of the GeoDMS 7 series and was dropped in GeoDMS 20.17.0, since that cache has not existed
since the 8 series (see [[Strategic decoupling]]). A configuration still using it keeps
working, warns as above, and writes to a literal `calcCacheDir` folder instead of the former
`%localDataProjDir%/CalcCache<platform>.v<major>.<minor>`.











