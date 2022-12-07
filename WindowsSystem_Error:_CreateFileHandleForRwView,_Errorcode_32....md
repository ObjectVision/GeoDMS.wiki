---
title: WindowsSystem Error: CreateFileHandleForRwView, Errorcode 32...
permalink: /WindowsSystem_Error:_CreateFileHandleForRwView,_Errorcode_32.../
---

If another instance of the GeoDMS (GUI or batch) for the same project is
already running, an error like the following is generated:

[<File:geodms_know_issue_running_instance.png>](/File:geodms_know_issue_running_instance.png "wikilink")

The running instance locks the [CalcCache](/CalcCache "wikilink"), this
locking results in the presented error.

## solution

Do not run the same project twice, wait for the first instance is
finished before rerunning.