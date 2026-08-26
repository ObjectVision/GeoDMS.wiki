The GeoDMS stores settings, in use for multiple projects, in the Windows Registry. In earlier versions of the GeoDMS these settings were also partly stored in a config.ini file.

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

In earlier versions settings were also stored in Computer\\HKEY_CURRENT_USER\\Software\\ObjectVision\\DMS. You might find some settings here, but new GeoDMS versions do not use these anymore.

## settings

-   **DmsEditor**: path to the [[Configuration File Editor]]. This path can be set/edited with the [[GUI|GeoDMS GUI]], Tools > Options > General Settings > External programs > DMS editor.
-   **ErrBoxHeight**: the height of the last size of the error box. The size of the Error dialog can be changed from the control in the right corner, this size is stored.
-   **ErrBoxWidth**: the width of the last size of the error box. The size of the Error dialog can be changed from the control in the right corner, this size is stored.
-   **FuncList**: an url referring to where the list of operators and functions can be found (default: <https://www.geodms.nl/operators-a-functions>). The url is activated with the [[GUI|GeoDMS GUI]], Help > Index menu.
-   **GeneralUrl**: an url referring to root file of the GeoDMS documentation (default: <https://www.geodms.nl>), currently not in use.
-   **HelpFileUrl**: an url referring to the root file for the help documentation (default: <https://www.geodms.nl>). The url is activated with the [[GUI|GeoDMS GUI]], Help > Online menu.
-   **LastConfigFile**: the path to the last opened configuration. Up to GeoDMS 20.15.x a new GeoDMS application started with this configuration; **since GeoDMS 20.16.0 it does not**, unless _ReopenLastConfigAtStartup_ is set. The value is also what File > Reopen last Configuration (Alt-R) opens when no configuration is loaded. Open another configuration with the [[GUI|GeoDMS GUI]], File > Open configuration dialog to open a new configuration.
-   **LocalDataDir**: the path to the [[LocalDataDir]], where temporary results are stored. This path can be set/edited with the [[GUI|GeoDMS GUI]], Tools > Options > General Settings > LocalDataDir.
-   **MemoryDrainage**: (GeoDMS 20.11.0 and later) 1 = hand freed memory blocks back to the operating system once memory use passes the MemoryFlushThreshold percentage (default), 0 = keep them in the free store for re-use. Draining lowers the memory a long calculation holds, at the cost of some extra allocation work. Can be set with the [[GUI|GeoDMS GUI]], Settings > Local machine options > Parallel Processing > *F: Free-store drainage* (GeoDMS 20.11.1 and later), or per run with the /SF resp. /CF command line options.
-   **MemoryFlushThreshold**: a percentage used to indicate the size of the internal ram memory that might be used before data is flushed to disk. The percentage can be set/edited with the [[GUI|GeoDMS GUI]], Tools > Options > Current configuration > Treshold for Memory Flushing wait procedure. 
      It is advised to keep this setting to its default value.
-   **ReopenLastConfigAtStartup**: (GeoDMS 20.16.0 and later) 1 = load the _LastConfigFile_ configuration again when the [[GUI|GeoDMS GUI]] is started without a configuration on the command line, 0 = start with an empty project (default). Can be set with the [[GUI|GeoDMS GUI]], Settings > [[GUI options|GUI Options dialog]] > Startup > _Reopen last configuration at startup_. Before GeoDMS 20.16.0 the last configuration was always reopened, from GeoDMS 20.0.4 after a confirmation dialog.
-   **ResourceAwareScheduling**: (GeoDMS 20.10.0 and later) mode of [[Resource-aware-scheduling]]: 0 = off (default), 1 = shadow (log-only), 2 = enforce. Usually set per run with the /Sq resp. /SQ command line options rather than persistently in the registry; from GeoDMS 20.11.1 it can also be set with the [[GUI|GeoDMS GUI]], Settings > Local machine options > Parallel Processing > *q:* resp. *Q: Resource-aware scheduling*.
-   **SchedulerBudgetMB**: (GeoDMS 20.10.0 and later) memory budget in MB for the admission gate of [[Resource-aware-scheduling]]. The default 0 means: derive the budget from the physical memory and the MemoryFlushThreshold percentage. Can be set per run with the /SB command line option.
-   **SourceDataDir**: the path to the [[SourceDataDir]], where source data for one or more projects are stored. This path can be set/edited with  the [[GUI|GeoDMS GUI]], Tools > Options > General Settings > SourceDataDir.
-   **StatusFlags**: a bit mask holding multiple status flags (e.g. whether parallel processing is in use, and whether hidden items are shown). These settings can be set/edited with the [[GUI|GeoDMS GUI]], Settings > [[GUI options|GUI Options dialog]] and Settings > Local machine options, and each of them can be overruled for a single run with the /S*X* resp. /C*X* command line options — see [[Command line options]] for the full table.
-   **SwapfileMinSize**: **removed in GeoDMS 20.17.0**; only ever relevant to GeoDMS 7 and earlier, which stored intermediate results in the CalcCache, an automatic disk cache. The setting indicated the minimum data size for a data item to be swapped to disk. It stopped having any effect in the GeoDMS 8 series, and the key is no longer read at all — an existing value in the registry is simply ignored and can be deleted. See [[Strategic decoupling]] for how stable intermediates are persisted now.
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