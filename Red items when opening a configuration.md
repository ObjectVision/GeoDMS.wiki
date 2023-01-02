---
title: Red items when opening a configuration
permalink: /Red_items_when_opening_a_configuration/
---

[File:
geodms_know_issue_missing_data.png](/File:_geodms_know_issue_missing_data.png "wikilink")

When opening a project, it can occur that source data can not be read.
Items become red and errors are generated.

This usually indicates the
[placeholder](/Folders_and_Placeholders "wikilink")
[SourceDataDir](/SourceDataDir "wikilink") used in the configuration,
refers to a folder on your local machine not containing the source data
used in your project.

## solution

Open the Options dialog with the Tools \> Options menu item in the
[GeoDMS GUI](/GeoDMS_GUI "wikilink"). Activate the Advanced tab.

[<File:geodms_options_general.png>](/File:geodms_options_general.png "wikilink")

The [SourceDataDir](/SourceDataDir "wikilink") control indicates to
which folder on your local machine the
[SourceDataDir](/SourceDataDir "wikilink")
[placeholder](/Folders_and_Placeholders "wikilink") refers. There are
two options to solve the issue:

1.  Move (or copy) the source data of your project on your local machine
    to the folder indicated in this control.
2.  Or adjust the value in the control, click OK, close the application
    and restart it to activate the new value.

Check also if the [LocalDataDir](/LocalDataDir "wikilink") control
refers to an existing folder on your local machine with enough space. Do
not configure a network drive as LocalDataDir.