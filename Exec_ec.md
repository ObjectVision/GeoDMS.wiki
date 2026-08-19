*[[File, Folder and Read functions]] exec(ute)_ec(errorcode)*

## syntax

- exec_ec(*command line*)
- exec_ec(*command line*, *current folder path*)
- exec_ec(*application name*, *command line*, *current folder path*)

## definition

**executes** the *command line* [[argument]] and returns its [ExitCode](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--0-499-).

It does so by calling CreateProcessA(application name, command line, NULL, NULL, TRUE, 0, NULL, NULL, zeroes, zeroes) where application name is NULL when not specified, in which case the application to start is derived from the command line. Once started, command line is what the child process will see when calling GetCommandLine(). See also: Environment.cpp.

When no current folder path is specified, the current folder is inherited from the GeoDms process, which usually is set to the project folder of the last loaded configuration.


You can use such a result in the construction of a storage name of a data source which guarantees that it will only be known after completion of that process.

## applies to

- *command* with string [[value type]]

## example

This example shows how to use the *exec_ec* function to make a list of files in a folder and store the resulting list in a text file, that can be used later in the process to read all files from the folder.

The CanGenerate parameter can be used in your expression to process all files, making sure the list of files or an error code is generated first.

```
container folderinfo
{
  container impl
  {
     parameter<string> FileNameDirInfo := '%LocalDataProjDir%/dirinfo_' + date +'.str';
     parameter<string> DirCmdOrg       := Expand(., 'Dir '+ XmlDir +'/*.xml > ' + FileNameDirInfo);
     parameter<string> DirCmd          := Replace(DirCmdOrg, '/', '\\') + ' /B';
   }

   parameter<uint32> writeFileList     := 
      exec_ec(Expand(., '%env:ComSpec%'), '/c ' + impl/DirCmd, Expand(., '%LocalDataProjDir%'));
   parameter<bool>   CanGenerate       := writeFileList== 0;
}
```

```
container wait_for_exec_ec
{
    parameter<uint32> exitcode := exec_ec(
        "python",
        "C:/path/to/script.py --output C:/path/to/output.csv"
    );
    unit<uint32> output
        StorageName   = = "C:/path/to/output" + String(exitcode - exitcode) + ".csv"
        StorageType   = "gdal.vect"
        StorageReadOnly = "True"
    {
        attribute<String> indicator_A;
    }
}
```

The term `String(exitcode - exitcode)` always evaluates to the string `"0"`, so it does not change the resulting file name. Its only purpose is to make the [[StorageName]] **depend on** *exitcode*: because the storage name can only be determined after *exitcode* is known, the GeoDMS first runs the *exec_ec* process (the Python script) and only then opens *output* and reads it. This guarantees the script has finished before its output is read.

### what the child process writes to stdout and stderr

**Since GeoDMS 20.16.0** the GeoDMS gives the child one pipe for both its *stdout* and
its *stderr* and copies what arrives into the message log, line by line, as
`exec: <line>` under the *commands* message category. Before that release the child
simply inherited the GeoDms std handles: under [[GeoDMS GUI]], which has no console,
a failing *Rscript* or *python* left nothing behind but its ExitCode, which made a
broken script very hard to diagnose.

Two details worth knowing:

- A redirection inside the command itself still wins, as it always did. In
  `cmd /c dir *.shp > dirinfo.str` the listing goes to the file and only what is *not*
  redirected reaches the message log.
- At most 1 MB of child output is copied into the log. Beyond that the output is still
  read - not reading it would block the child once the pipe buffer fills - but no longer
  reported, and a warning says so once.

**Also since GeoDMS 20.16.0**, a child that runs for a long time reports
`exec: still waiting for <program> after <n> seconds` every ten seconds, so that a
multi-minute model run is not a silent black box. Note that *exec_ec* still occupies the
main thread for the duration of the child: the operator has external effects, which keeps
it off the worker pool, so the GeoDms user interface does not repaint while a child runs.

## when does *exec_ec* run?

*exec_ec* carries the *calc_requires_metainfo* operator policy: the child process is
started while the GeoDMS is still establishing **meta-information**, before any data is
calculated. That is precisely what makes the [[StorageName]] construction above work -
the storage name of *output* cannot be established until *exitcode* is known, so the
child runs first and the file is read afterwards.

The same property sets a hard limit in the other direction.

## a storage the GeoDMS writes cannot be ordered before an *exec_ec*

**A storage that the GeoDMS itself writes cannot be forced to happen before an *exec_ec*
within a single run**, because writing happens when data is calculated, which is *after*
meta-information. Each of the following was tried and does **not** force the write first:

- `PropValue(input, 'StorageName')`. PropValue only reads the property text; its first
  argument carries the *calc_never* argument policy, so the named item is never
  calculated. An earlier version of this page claimed that this construction forces the
  input to be written first - **that was wrong**, and a configuration relying on it runs
  the child against a missing or stale input file.
- [[ExplicitSuppliers]] on the *exec_ec* parameter, naming either the write unit or one
  of its attributes.
- A data dependency such as `sum(input/id)` woven into the command line.

[[ExplicitSuppliers]] *is* the right tool for the opposite order: an item that may only be
read **after** an *exec_ec* has run. This is how a revision-info file is picked up in the
2UP configuration:

```
container SvnImpl
{
   parameter<String> RevisionInfoCmd := Replace(Expand(., 'SubWCRev %projDir% > %projDir%/SubWCRevData.str'), '/', '\\');
   container Writer := exec_ec(Expand(., '%env:ComSpec%'), '/c ' + RevisionInfoCmd, Expand(., '%projdir%'));
}
...
parameter<string> RevisionInfo
:  StorageName       = "%projDir%/SubWCRevData.str"
,  ExplicitSuppliers = "SvnImpl/Writer";
```

## writing, running and reading: drive the steps from a batch file

Because of the above, a full round trip **write &rarr; run &rarr; read** has to be driven
from outside the GeoDMS, with one [[GeoDmsRun|User-Guide-GeoDMS-Run]] call per step. Each call is a separate
process, so step *n+1* starts only after step *n* has finished and closed its files -
which settles the synchronisation question completely, and is a good deal easier to debug
than one long dependency chain.

`RunModel.cmd`:

```
@echo off
set GEODMS="C:\Program Files\ObjectVision\GeoDms20.16.0\GeoDmsRun.exe"
set CFG=%~dp0cfg\main.dms

rem 1. let the GeoDMS calculate and write the input file
%GEODMS% %CFG% /run_model/input
if errorlevel 1 exit /b 1

rem 2. run the external model on it
%GEODMS% %CFG% /run_model/exitcode
if errorlevel 1 exit /b 1

rem 3. calculate whatever consumes the model output
%GEODMS% %CFG% /run_model/result
```

with a configuration along these lines:

```
container run_model
{
   parameter<string> Dir := Expand(., '%LocalDataProjDir%/temp');

   // step 1: written by the GeoDMS when /run_model/input is requested
   unit<uint32> input := src/objecten
   ,  StorageName     = "= Dir + '/input.parquet'"
   ,  StorageType     = "gdalwrite.vect"
   ,  StorageReadOnly = "False"
   {
      attribute<uint32>  id          := src/objecten/id;
      attribute<float32> oppervlakte := src/objecten/oppervlakte;
   }

   // step 2: run the script on it
   parameter<uint32> exitcode := exec_ec("python"
      ,  '"%LocalDataProjDir%/Python/script.py" "' + Dir + '/input.parquet"'
      ,  Dir);

   // step 3: read the output; the ExitCode in the StorageName makes the read wait for step 2
   unit<uint32> output
   :  StorageName     = "= exitcode == 0 ? Dir + '/output.parquet' : ''"
   ,  StorageType     = "gdal.vect"
   ,  StorageReadOnly = "True"
   {
      attribute<float32> result;
   }

   parameter<float32> total := sum(output/result);
}
```

Note that steps 2 and 3 may share one call, as in the example above: within that call the
ExitCode ordering does hold, since both happen at meta-information time. It is only the
GeoDMS *write* in step 1 that has to be a call of its own.

See [[parquet]] for the exchange format and for how to relate the read *output* domain to
an already configured domain, [[R]] for running an R model this way, and [[Julia]] for a
production pipeline that does exactly this across many study areas.

## see also

- [[exec]]
- [[execDll]]
- [[ExplicitSuppliers]]
- [[parquet]]
- [[R]]
- [[Julia]]