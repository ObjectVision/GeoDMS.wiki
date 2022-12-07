---
title: Folders and Placeholders
permalink: /Folders_and_Placeholders/
---

## folders

For a [GeoDMS](/GeoDMS "wikilink") project folders (and subfolders) with
the following content are relevant:

-   installed [Software](/GeoDms_Setups "wikilink")
-   project specific configuration, data and documentation files
-   project specific (intermediate) results and exports.

## placeholders

In [GeoDMS](/GeoDMS "wikilink") configurations placeholders with logical
names like [SourceDataDir](/SourceDataDir "wikilink") and
[LocalDataDir](/LocalDataDir "wikilink") are used for folders.

They make configurations clear and easily transferable to other
locations/machines. It is advised to use these placeholders, although
physical path names are also allowed.

All placeholders used in a storageName or as second argument of the
[expand](/expand "wikilink") function, starting and ending with a %
character will be expanded, e.g. [StorageName](/StorageName "wikilink")
= "'%SourceDataDir%/brondata.csv'".

The last column in the next table presents the expanded values for a
project folder: C:/prj/nl_later.

<table>
<tbody>
<tr class="odd">
<td><p><strong>Placeholder</strong></p></td>
<td><p><strong>Description</strong></p></td>
<td><p><strong>Default Value</strong></p></td>
<td><p><strong>Expanded Value (example)</strong></p></td>
</tr>
<tr class="even">
<td><p><strong>%currentDir%</strong></p></td>
<td><p>The folder of the root configuration file that is opened by the GUI. For shipped configurations this is usually the cfg subfolder of the projDir.</p></td>
<td><p><strong></strong></p></td>
<td><p>C:\prj\nl_later\cfg</p></td>
</tr>
<tr class="odd">
<td><p><strong>%exeDir%</strong></p></td>
<td><p>The folder in which the software is installed.</p></td>
<td><p>non-overridable</p></td>
<td><p>C:\Program Files\ObjectVision\GeoDMS<versionnr></p></td>
</tr>
<tr class="even">
<td><p><strong>%programFiles32%</strong></p></td>
<td><p>The folder that contains the (32 bit) programs, known as the value of %env:Program Files (x86)% or if that is empty (such as on 32 bit platforms): the value of %env:Program Files% (see %env:xxx% below).</p></td>
<td><p>non-overridable</p></td>
<td><p>c:\Program Files</p></td>
</tr>
<tr class="odd">
<td><p><strong>%projDir%</strong></p></td>
<td><p>The full name of the project specific folder containing the (original) configuration, data and documentation folders. non-overridable</p></td>
<td><p>%currentDir%\..</p></td>
<td><p>C:\prj\nl_later</p></td>
</tr>
<tr class="even">
<td><p><strong>%projBase%</strong></p></td>
<td><p>Parent of the projDir. non-overridable</p></td>
<td><p>%projDir%\..</p></td>
<td><p>C:\prj</p></td>
</tr>
<tr class="odd">
<td><p><strong>%configDir%</strong></p></td>
<td><p>The directory in which the <a href="/config.ini" title="wikilink">config.ini</a> and a set of configuration files are located. By default this is a subfolder of the projDir with as name the project name.</p></td>
<td><p>%currentDir%\%projName%</p></td>
<td><p>C:\prj\nl_later\cfg\nl_later</p></td>
</tr>
<tr class="even">
<td><p><strong>%dataDir%</strong></p></td>
<td><p>The base folder containing the project specific primary data files, often also organised in subfolders.</p></td>
<td><p>%sourceDataProjDir%\data</p></td>
<td><p>C:\prj\nl_later\data</p></td>
</tr>
<tr class="odd">
<td><p><strong>%<a href="/LocalDataDir" title="wikilink">LocalDataDir</a>%</strong></p></td>
<td><p>The default base folder used for the project specific localDataProjDirs. The local data folder is written to the Windows Registry (HKE_CURRENT_USER/Software/ObjectVision/DMS).</p></td>
<td><p>C:\LocalData</p></td>
<td><p>C:\LocalData</p></td>
</tr>
<tr class="even">
<td><p><strong>%LocalDataProjDir%</strong></p></td>
<td><p>The base folder used for the project specific (intermediate) results (CalcCache) and exports. Views are exported to this folder, unless otherwise configured in a ExportSettings container of a view definition.</p></td>
<td><p>%localDataDir%/%projName%</p></td>
<td><p>C:/LocalData/nl_later</p></td>
</tr>
<tr class="odd">
<td><p><strong>%<a href="/SourceDataDir" title="wikilink">SourceDataDir</a>%</strong></p></td>
<td></td>
<td><p>c:/SourceData</p></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>%sourceDataProjDir%</strong></p></td>
<td></td>
<td><p>%sourceDataDir%/%projName%</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>%CalcCacheDir%</strong></p></td>
<td><p>The folder used for the for project specific (intermediate) results (CalcCache).</p></td>
<td><p>%localDataProjDir%/ CalcCache</p></td>
<td><p>C:/LocalData/nl_later/<br />
CalcCache</p></td>
</tr>
<tr class="even">
<td><p><strong>%DateTime%</strong></p></td>
<td><p>Resolves %DateTime% placeholder to current time in local system time using format: YYYY-m-D_H-M-S (available since GeoDMS 8.044)</p></td>
<td><p>non-overridable</p></td>
<td></td>
</tr>
</tbody>
</table>

Documentation files are often placed in a doc folder of the project
folder. There is no placeholder for this folder and can be referred at
by '/doc'.

When a configuration is opened, the [GeoDMS](/GeoDMS "wikilink")
considers the folder that containing the root configuration file as
currentDir. The physical paths for the other logical folders in the
configuration are derived from this path, but can be overruled by
entries in the ConfigSettings container. Since the must be known before
the configuration is opened(because the /bin/DmsProject.dll must be
loaded) and the , , and must be known before any calculation starts
(including derivation of ConfigSettings values), these placeholders are
only overridable in the [config.ini](/config.ini "wikilink") file.

There are also other placeholders that refer to other parts of the
execution environment and sometimes based on the context of usage:

|                       |                                                                                                                                                                                                                                                                                                                                                             |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Placeholder           | Description                                                                                                                                                                                                                                                                                                                                                 |
| **%projName%**        | folder name of %projName%                                                                                                                                                                                                                                                                                                                                   |
| **%env:xxx%**         | is expanded to the value of environment variable with the name xxx.                                                                                                                                                                                                                                                                                         |
| **%storageBaseName%** | is expanded to the base name of a storage (excluding the filename extension)                                                                                                                                                                                                                                                                                |
| **%geoDmsVersion%**   |                                                                                                                                                                                                                                                                                                                                                             |
| **%osversion%**       |                                                                                                                                                                                                                                                                                                                                                             |
| **%username%**        |                                                                                                                                                                                                                                                                                                                                                             |
| **%computername%**    |                                                                                                                                                                                                                                                                                                                                                             |
| %XXX%                 | (for XXX not matching any of the above) if XXX is defined as parameter<string> in /ConfigSettings/Overridable, take the value of that parameter. If the user override that value in the GUI in Tools->Options->Config Settings, the override value is taken (which is stored as machine specific registry setting under Software/ObjectVision/Overridable). |