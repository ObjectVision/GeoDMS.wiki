---
title: User Guide
permalink: /User_Guide/
---

User's Guides are available in assisting users how to work with the
[GeoDMS GUI](/GeoDMS_GUI "wikilink") and
[GeoDMSRun](/GeoDMSRun "wikilink") for available projects.

In the section [How To Model](/How_To_Model "wikilink") information van
be found on editing a model configuration or setting up a new project.

## GeoDMS GUI

User Guides of the [GeoDMS GUI](/GeoDMS_GUI "wikilink") (pdf format) are
available for the multiple versions. They can also be used for
intermediate versions, as the changes to the GUI per versions are
usually limited.
If substantial changes are made to the GUI, a new version of the User
Guide will be made available.

-   [version 7309, examples LUS Demo (1.5
    mb)](https://www.geodms.nl/downloads/UserGuide/USERGUIDE_GEODMS_GUI_7309.pdf)
-   [version 7198, examples LUS Demo (1.5
    mb)](https://www.geodms.nl/downloads/UserGuide/USERGUIDE_GEODMS_GUI_7198.pdf)
-   [version 7180, examples LUS Demo (1.7
    mb)](https://www.geodms.nl/downloads/UserGuide/USERGUIDE_GEODMS_GUI_7180.pdf)
-   [version 7130, examples GeoDMS Course (1.5
    mb)](https://www.geodms.nl/downloads/UserGuide/USERGUIDEGeoDMSGUI7.130.pdf)
-   [version 5.88, examples Wonen, Zorg en WelzijnVerkenner (1
    mb)](https://www.geodms.nl/downloads/UserGuide/USERGUIDE_GEODMS_GUI_WZWV_588.pdf)
-   [version 5.64, examples Ruimtescanner (2.5
    mb)](https://www.geodms.nl/downloads/UserGuide/USERGUIDE_GEODMS_GUI_RS_564.pdf)

## GeoDMS Run

To run the [GeoDMSRun](/GeoDMSRun "wikilink"), activate the Command
Prompt Window. The GeoDMSRun.exe can then be activated from the [command
line](https://en.wikipedia.org/wiki/Command-line_interface). The
following parameters can/need to be specified:

-   (Optional) */Llogfilename* (since version 5.55)
-   (Optional) any combination of /C1 /S1 /C2 /S2 /C3 /S3 to Clear or
    Set Multiple Threading level 1, 2, or 3. If these parameters are not
    configured, the default settings (see the GUI, Tools> Options>
    Advanced dialog) are used. S3 will be used for tile pipelining in
    the near future, at the moment this setting this parameter has no
    effect.
-   (Required) *ConfigFileName*
-   zero or more [tree item](/tree_item "wikilink") names (space
    separated) to be calculated. Multiple item names can be specified,
    calculated results will be saved in storage's were configured.

### examples

1: Update the results/pages item in the
*C:\\svn\\GeoDMS\\dev\\webgen\\cfg\\dms.dms* configuration

`"C:\Program Files\ObjectVision\GeoDms7317\GeoDmsRun.exe" "C:\svn\GeoDMS\dev\webgen\cfg\dms.dms" /Results/pages           `

2: Update the *Arithmetics/plus/test_attr* and
*Arithmetics/sub/test_attr* items in the
*C:\\svn\\GeoDMS\\dev\\tst\\Operator\\cfg\\operator.dms* configuration

`"C:\Program Files\ObjectVision\GeoDms7317\GeoDmsRun.exe" "C:\svn\GeoDMS\dev\tst\Operator\cfg\operator.dms" /Arithmetics/plus/test_attr /Arithmetics/sub/test_attr          `

3: Update the results/pages item in the
*C:\\svn\\GeoDMS\\dev\\webgen\\cfg\\dms.dms* configuration with log
information stored in the *C:\\tmp\\log.txt* file.

`"C:\Program Files\ObjectVision\GeoDms7317\GeoDmsRun.exe" "/LC:\tmp\log.txt" "C:\svn\GeoDMS\dev\webgen\cfg\dms.dms" /Results/pages`

4: Update the *results/pages* item in the
*C:\\svn\\GeoDMS\\dev\\webgen\\cfg\\dms.dms* configuration with Multi
Tasking [StatusFlags](/StatusFlags "wikilink") 1 and 2 set (even if
these are not the default settings).

`"C:\Program Files\ObjectVision\GeoDms7317\GeoDmsRun.exe" /S1 /S2 "C:\svn\GeoDMS\dev\webgen\cfg\dms.dms" /Results/pages`

Quotes in the examples are needed for the file names, as spaces may
occur in these names. In the [tree item](/tree_item "wikilink") names
quotes are not needed, as spaces are not allowed in these names. Note
that: The value for [LocalDataDir](/LocalDataDir "wikilink") is read
from the registry key Software\\ObjectVision\\DMS\\LocalDataDir
(default: C:\\LocalData) which can be changed in the Tools->Options
dialog from the [GeoDMS GUI](/GeoDMS_GUI "wikilink") .
%localDataProjDir% is usually defined as
[LocalDataDir](/LocalDataDir "wikilink")/%projName%.

The [GeoDMS GUI](/GeoDMS_GUI "wikilink") settings about logging as saved
in the registry is ignored for the [GeoDMSRun](/GeoDMSRun "wikilink"),
use the /L option to enable logging.

Commands can alse be combined in a [batch
file](https://en.wikipedia.org/wiki/Batch_file).

### different CalcCaches

If you want to configure different [CalcCaches](/CalcCache "wikilink")
for different instances of GeoDMSRun.exe, use a batch file and set a
different [CalcCache](/CalcCache "wikilink") folder with the:

*SET GEODMS_DIRECTORIES_CALCCACHEDIR=C:\\localdata\\MyNewCalcCache*
statement before the GeoDMSRun statement.

See also [Use mutiple CalcCaches within a
project](/Use_mutiple_CalcCaches_within_a_project "wikilink")

### statistics

With the [GeoDMS](/GeoDMS "wikilink") run it is also possible to get
similar statistics as the Statistics detail page of a [data
item](/data_item "wikilink"), presented in a command box or written to a
file.

-   use the command **@statistics** after the name of the configuration
    and before the item name to get the statistics in the command box
-   use the command **@file** after the item name with a **filename** to
    store the statistics in a file

see the following two examples:

1: Generate the statistics for the results/att item in the
*C:\\svn\\GeoDMS\\dev\\webgen\\cfg\\dms.dms* configuration in a command
box

`"C:\Program Files\ObjectVision\GeoDms7317\GeoDmsRun.exe" "C:\svn\GeoDMS\dev\webgen\cfg\dms.dms"  @statistics /results/att`

2: Generate the statistics for the results/att item in the
*C:\\svn\\GeoDMS\\dev\\webgen\\cfg\\dms.dms* configuration and write the
results to the file: D:\\log\\stat_att.txt

`"C:\Program Files\ObjectVision\GeoDms7317\GeoDmsRun.exe" "C:\svn\GeoDMS\dev\webgen\cfg\dms.dms"  @statistics /results/att @file D:\log\stat_att.txt`