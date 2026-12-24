_[[User Guide GeoDMS GUI]]_ - Local machine Options dialog

You open the Local machine Options dialog from the Settings main menu option.

## dialog

The settings in this dialog concern the interface between the GeoDMS and the local machine (computer).

![](images/GUI/local_machine_options.png)

You can set the following options. A path or an editor that you do not change is not stored, so a default stays a default until you choose something else.

Paths:

* Local Data: the base folder for (temporary) results. The default is C:\LocalData on Windows and /tmp/geodms/LocalData on Linux, and you can change it here. See [[Folders and Placeholders]] for more information on folders and placeholders in the GeoDMS.
* Source Data: the base folder for source data, which is often used in more than one project. The default is C:\SourceData on Windows and /tmp/geodms/SourceData on Linux, and you can change it here. See [[Folders and Placeholders]] for more information on folders and placeholders in the GeoDMS.

Configuration File Editor:

* Application: the path to an external text editor, used to view or edit configuration files. The Edit > Open in Editor menu option opens this [[Configuration File Editor]]. To open the editor with the relevant configuration file on the relevant line, set the Parameters option. As long as no editor is set, this is Notepad++ on Windows, and on Linux the program that the desktop has chosen for the file type, which does not go to the line.
* Parameters: these are needed to open the Configuration File Editor with the relevant configuration file on the relevant line. You can set the following parameters (see also the blue button with the i):
   - %F: file; paths with spaces need "" around them
   - %L: the line number in the file; Notepad++, for instance, takes it as -n%L
   - %C: the column number
   - %projDir%: the project folder, which Visual Studio Code opens as its workspace
* Set default parameters for the editor: this button opens a menu of Visual Studio, Visual Studio Code and Notepad++ (and Notepad when Notepad++ is not installed). An editor that is not installed on the machine is shown but disabled. Choosing one fills in both Application and Parameters, which you can still change.

Parallel Processing:

In parallel processing, many calculations are carried out at the same time. Multiple cores perform the tasks, in separate threads. The current options are:

* Suspend view update to favor gui: keeps the GUI responsive. Further calculation steps are suspended whenever user events are queued, and resumed when the GUI is idle.
* Data-segment production as separate tasks: splits operations into separate tasks per data segment.
* Multiple operations simultaneously: performs multiple operations at the same time.
* Pipelined operations: pipelines the processing of data segments. The production of a data segment is delayed until a task requests that segment.

For background, see [[Multi Tasking|Multi-Tasking]]. In most cases we advise you to use the default settings. For specific configurations or machines it can be useful to change them.

The next row of options is about how memory is managed during a calculation, not about how many tasks run at the same time. Each of these options is stored as a separate registry setting. They are not part of the StatusFlags value, which holds the four options above.

* F: Free-store drainage: hands freed memory blocks back to the operating system once memory use passes the threshold set below. Without it, they are kept in the free store for re-use. This lowers the memory that a long calculation holds, at the cost of some extra allocation work. On by default. Stored as MemoryDrainage; see [[(Registry) Settings]].
* q: Resource-aware scheduling (shadow): predicts the memory footprint of each operation and logs which operations *would* be postponed. It does not actually postpone any. Use this to see what the feature would do, without any risk to the calculation.
* Q: Resource-aware scheduling (enforce): actually postpones an operation if its predicted footprint does not fit in the remaining memory budget. The operation waits until running operations have released memory.

The q and Q options are two modes of one setting, so ticking one clears the other. With neither ticked, resource-aware scheduling is off, which is the default. Both are stored as ResourceAwareScheduling. See [[Resource-aware-scheduling]] for what the feature does, how the budget is determined, and its current limitations.

Threshold for memory flushing wait procedure:

If your machine uses (almost) all its memory, it becomes less responsive. With this threshold you set the percentage of total memory in use at which the GeoDMS starts flushing memory to stay responsive. In general, a higher value makes the GeoDMS calculate faster, but less responsive for calculations with large datasets. In most cases we advise a value between 80% and 90%.

Logging:

* Write TraceLog file: the GeoDMS generates a log file, called trace.log. This file logs information about the calculation processes, and you can use it for debugging. The log file is saved in the project-specific subfolder of the configured Local Data placeholder.

