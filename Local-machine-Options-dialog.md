_[[User Guide GeoDMS GUI]]_ - Local machine Options dialog

The Local machine Options dialog can be activated from the Settings main menu option.

## dialog

The settings in this dialog are related to the interface between the GeoDMS and the local machine/computer. 

![](images/GUI/local_machine_options.png)

The following options can be set:

**Paths**
* **Local Data**: The folder configured here is used as the base folder for (temporary) results. See [[Folders and Placeholders]] for more information on directories and placeholders in the GeoDMS. The default setting for the Local Data is C:\LocalData. This default setting can be overruled here.
* **Source Data**: The folder configured here is used as the base folder for source data that is often used in multiple projects. See [[Folders and Placeholders]] for more information on directories and placeholders in the GeoDMS. The default setting for the Source Dir is C:\SourceData. This default setting can be overruled here.

**Configuration File Editor**
* **Application**: The path to an external text editor, used to view or edit configuration files. This [[Configuration File Editor]] is opened with the Edit > Open in Editor menu option. In order to open the editor with the relevant configuration file on the relevant line, set the Parameters option
* **Parameters**: Parameters are needed to open the Configuration File Editor with the relevant configuration file on the relevant line. The following 
parameters can be set (see also the blue button with the i):
   - %F: file, "" are needed for paths with spaces
   - -n%L: line number in the file
* **Set default parameters for the editor**: For Notepad ++ and Crimson Editor we have an advised set of parameters that can be set with this button. Based on the chosen application the correct set of parameters is chosen. 

**Parallel Processing**<br>
Parallel processing is a type of computation in which many calculations are carried out simultaneously by using multiple cores that perform tasks in separate threads. The current options are:
* **Suspend view update to favor gui**: keeps the GUI responsive by suspending further calculation steps whenever user events are queued, and resume these when idle.
* **Data-segment production as separate tasks**: split up operations into separate tasks per data-segment.
* **Multiple operations simultaneously**: performs multiple operations simultaneously.
* **Pipelined operations**: pipeline data-segment processing by delaying data-segment production to the tasks that request such segments.

It is advised to use the default settings in most cases. For specific configurations/machines it might be useful to deviate from these settings.

The next row of options (GeoDMS 20.11.1 and later) is about how memory is managed while calculating, rather than about how many tasks run at the same time. Each of these is stored as a registry setting of its own, not as part of the StatusFlags value that holds the four options above.
* **F: Free-store drainage**: hands freed memory blocks back to the operating system once memory use passes the threshold set below, instead of keeping them in the free store for re-use. This lowers the memory a long calculation holds, at the cost of some extra allocation work. On by default. Stored as **MemoryDrainage**, see [[(Registry) Settings]].
* **q: Resource-aware scheduling (shadow)**: predicts the memory footprint of each operation and logs which operations *would* be postponed, without actually postponing any. Use this to see what the feature would do, at no risk to the calculation.
* **Q: Resource-aware scheduling (enforce)**: actually postpones an operation whose predicted footprint does not fit the remaining memory budget, until running operations have released memory.

The **q** and **Q** options are two modes of one setting, so ticking one clears the other; with neither ticked, resource-aware scheduling is off, which is the default. Both are stored as **ResourceAwareScheduling**; see [[Resource-aware-scheduling]] for what the feature does, how the budget is determined and its current limitations.

**Threshold for memory flushing wait procedure**<br>
If your machine is using (almost) all its memory, it becomes less responsive. With this threshold you can set a percentage of the total memory used at which the GeoDMS starts flushing the memory to stay responsive. In general if you increase the value, the GeoDMS calculates faster, but becomes less responsive for calculations with large datasets. In most cases we advise to use a value between 80% and 90%.

**Logging**<br>
* **Write TraceLog file**:
This option activates the generation of a log file (called trace.log) by the GeoDMS. The trace.log file logs information about the calculation processes and can be used for debugging purposes. The log file is saved in the project specific subfolder of the configured Local Data placeholder.

