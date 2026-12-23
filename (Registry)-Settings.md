GeoDMS stores the settings that apply to multiple projects in the Windows Registry.

The settings are in use for all projects and installed GeoDMS versions on your local machine.

## registry path

The path for most of the settings in the registry is: 
```
Computer\HKEY_CURRENT_USER\Software\ObjectVision\%ComputerName%\GeoDMS.
```

This means the settings are user and machine specific. Only the set of recent files is located in:
```
Computer\HKEY_CURRENT_USER\Software\ObjectVision\DMS\RecentFiles 
```

Other settings that you may find under Computer\\HKEY_CURRENT_USER\\Software\\ObjectVision\\DMS are not read by GeoDMS.

## settings

-   **DmsEditor**: path to the [[Configuration File Editor]]. This path can be set/edited with the [[GUI|GeoDMS GUI]], Tools > Options > General Settings > External programs > DMS editor.
-   **ErrBoxHeight**: the height of the last size of the error box. The size of the Error dialog can be changed from the control in the right corner, this size is stored.
-   **ErrBoxWidth**: the width of the last size of the error box. The size of the Error dialog can be changed from the control in the right corner, this size is stored.
-   **FuncList**: an url referring to where the list of operators and functions can be found (default: <https://www.geodms.nl/operators-a-functions>). The url is activated with the [[GUI|GeoDMS GUI]], Help > Index menu.
-   **GeneralUrl**: an url referring to root file of the GeoDMS documentation (default: <https://www.geodms.nl>), currently not in use.
-   `HandoffThreadStackSizeMB`: the stack size in MB of a thread that takes over the work of updating the meta info or of taking interest when the stack of the current thread is nearly used up (see _StackHandoffThresholdKB_); default 64, at least 1 and at most 4095. A value outside those bounds is replaced by the nearest bound, with a warning. When the operating system refuses a thread with that stack, GeoDMS reports an error instead of ending the process.
-   **HelpFileUrl**: an url referring to the root file for the help documentation (default: <https://www.geodms.nl>). The url is activated with the [[GUI|GeoDMS GUI]], Help > Online menu.
-   `LastConfigFile`: the path to the last opened configuration. A new GeoDMS application starts with this configuration only when _ReopenLastConfigAtStartup_ is set. The value is also what File > Reopen last Configuration (Alt-R) opens when no configuration is loaded. To open another configuration, use File > Open configuration in the [[GUI|GeoDMS GUI]].
-   **LocalDataDir**: the path to the [[LocalDataDir]], where temporary results are stored. This path can be set/edited with the [[GUI|GeoDMS GUI]], Tools > Options > General Settings > LocalDataDir.
-   `MemoryDrainage`: 1 = hand freed memory blocks back to the operating system once memory use passes the MemoryFlushThreshold percentage (default), 0 = keep them in the free store for re-use. On Linux the MemoryFlushThreshold has no influence on this: there GeoDMS hands blocks back once 12 percent or less of the RAM is available. Draining lowers the memory a long calculation holds, at the cost of some extra allocation work. It can be set with the [[GUI|GeoDMS GUI]], Settings > Local machine options > Parallel Processing > *F: Free-store drainage*, or per run with the command line option /SF (on) or /CF (off).
-   **MemoryFlushThreshold**: a percentage used to indicate the size of the internal ram memory that might be used before data is flushed to disk. The percentage can be set/edited with the [[GUI|GeoDMS GUI]], Tools > Options > Current configuration > Treshold for Memory Flushing wait procedure. 
      It is advised to keep this setting to its default value.
-   `ReopenLastConfigAtStartup`: 1 = load the _LastConfigFile_ configuration again when the [[GUI|GeoDMS GUI]] is started without a configuration on the command line, 0 = start with an empty project (default). It can be set with the [[GUI|GeoDMS GUI]], Settings > [[GUI options|GUI Options dialog]] > Startup > _Reopen last configuration at startup_.
-   `ResourceAwareScheduling`: the mode of [[Resource-aware-scheduling]]: 0 = off (default), 1 = shadow (log-only), 2 = enforce. It is usually set per run, with the command line option /Sq for shadow or /SQ for enforce, rather than persistently in the registry; it can also be set with the [[GUI|GeoDMS GUI]], Settings > Local machine options > Parallel Processing > *q:* (shadow) or *Q: Resource-aware scheduling* (enforce).
-   `SchedulerBudgetMB`: the memory budget in MB for the admission gate of [[Resource-aware-scheduling]]. The default 0 means: derive the budget from the physical memory and the MemoryFlushThreshold percentage. It can be set per run with the /SB command line option.
-   **SourceDataDir**: the path to the [[SourceDataDir]], where source data for one or more projects are stored. This path can be set/edited with  the [[GUI|GeoDMS GUI]], Tools > Options > General Settings > SourceDataDir.
-   `StackHandoffThresholdKB`: when no more of the stack is left than this number of KB, updating the meta info, taking interest in the suppliers of an item or calculating an item from its arguments continues on a new thread with a stack of _HandoffThreadStackSizeMB_, and the current thread waits for it. This keeps a configuration that nests very deep, such as an iterated calculation in which each step refers to the previous one, from running out of stack. Default 320, at least 128. A threshold that would leave a new thread less than 256 KB of its stack is lowered to leave that much, with a warning, since otherwise every new thread would hand its work on at once. GeoDmsRun reports at the end of a run how often each place handed off and the lowest remaining stack it measured, in lines that start with `Stack hand-offs in `.
-   **StatusFlags**: a bit mask holding multiple status flags (e.g. whether parallel processing is in use, and whether hidden items are shown). These settings can be set/edited with the [[GUI|GeoDMS GUI]], Settings > [[GUI options|GUI Options dialog]] and Settings > Local machine options, and each of them can be overruled for a single run with the /S*X* resp. /C*X* command line options — see [[Command line options]] for the full table.
-   `SwapfileMinSize`: not read by GeoDMS; an existing value in the registry is ignored and can be deleted. To store stable intermediate results on disk, see [[Strategic decoupling]].

The settings `StackHandoffThresholdKB` and `HandoffThreadStackSizeMB` can each be overruled for a single process with an environment variable `GEODMS_settings_<name>`, for instance `GEODMS_settings_StackHandoffThresholdKB=1024`, without changing the registry. The variable holds a decimal number; another value is ignored.

<!-- -->
-   **RecentFiles**: the set of recently opened configuration files.

Multiple other entries might be stored in the registry. These are configuration settings from a specific configuration that can be used in other projects as well. Use the following syntax to configure such settings:

```
container ConfigSettings 
{
   container Overridable 
   {
      parameter<string> CBSDir: ['%sourceDataDir%/CBS'];
   }
}
```

The values for these settings can be edited with the [[GUI|GeoDMS GUI]], Tools > Options > Tab: Configuration