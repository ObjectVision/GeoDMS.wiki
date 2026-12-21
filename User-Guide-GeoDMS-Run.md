[[GeoDMSRun]] (`GeoDmsRun.exe`) updates [[tree items|tree item]] without a user interface, from a shell or from a script. It is the tool of choice for batch calculations, nightly runs, CI checks and any "calculate this and write it to its storage" job.

You can drive it from either shell that ships with Windows:

- **Command Prompt** (`cmd.exe`) — the classic way; still the right choice for the `.cmd` / `.bat` files that many GeoDMS projects already use.
- **PowerShell** (`powershell.exe` 5.1, or the modern `pwsh.exe` 7.x) — the recommended shell for new automation: real error handling, structured output, `Tee-Object` logging, and no `%ErrorLevel%` quoting traps.

Both are documented below. Everything about the *program* (options, item names, exit codes) is identical; only the *shell syntax* differs.

## command line

```
GeoDmsRun.exe [/L<LogFileName>] [/S<X> /C<X> ...] <ConfigFileName> [<ItemOrCommand> ...]
```

The arguments are processed strictly left to right.

| Argument | Required | Description |
|---|---|---|
| `/L<LogFileName>` | optional | Write a log file. Must be the very first argument. No space between `/L` and the path (`/LC:\tmp\log.txt`). |
| `/S<X>` / `/C<X>` | optional | **S**et or **C**lear a status flag `<X>`. Any number of them, in any order, but they must come **before** the configuration file name. See [status flags](#status-flags). |
| `<ConfigFileName>` | **required** | The `.dms` configuration to load. A relative name, with or without a folder part, is relative to the current folder. |
| `<ItemOrCommand>` | zero or more | [[Tree item\|tree item]] paths to calculate, and/or `@…` [action commands](#item-action-commands). Results are written to the storages configured for those items. |

Anything else that starts with `/` (on Linux: with `-`) after the status flags is rejected with
*"Unknown command-line option …"* and exit code 2. The message names the accepted options and points
at [[Command line options|Command-line-options]], the reference page for both executables.

### status flags

The complete, authoritative table of `/S<X>` / `/C<X>` flags — for both executables — is on
[[Command line options|Command-line-options]]. The ones that matter for a batch run are:

| Flag | Meaning |
|---|---|
| `/S1` `/S2` `/S3` | Set multiple-threading level 1, 2 and 3. `/C1` `/C2` `/C3` clear them. |
| `/SW` / `/CW` | Show / hide warnings about deprecated case mix-ups in tokens (item and function names). |
| `/SM` / `/CM` | Set / clear debug mode. |
| `/SH` / `/CH` | Show / hide the thousand separator in reported numbers. |
| `/Sq` / `/SQ` | Enable [[resource-aware scheduling\|Resource-aware-scheduling]] for this run: `/Sq` in shadow mode, which only logs, and `/SQ` in enforce mode; `/Cq` or `/CQ` switch it off. Off by default. |
| `/SB<MB>` | Cap the admission memory budget of resource-aware scheduling at `<MB>` megabytes, e.g. `/SB65536` for 64 GB. As with `/L`, there is no space before the number. `/CB` restores the budget derived from the machine. |
| `/SF` / `/CF` | Switch free-store drainage on (the default) / off. With drainage on, freed memory blocks are handed back to the operating system once memory use passes the `MemoryFlushThreshold` percentage, instead of being kept in the free store for re-use. See MemoryDrainage in [[(Registry) Settings]]. |
| `/SP` / `/CP` | Switch performance logging on / off (off by default). With `/SP`, each operation and storage read logs a timing and memory-estimate line under the `[performance]` tag. The memory diagnostic lines also appear only with this flag on: the per-allocation `huge alloc N[MB]; live now M[MB]` line, the periodic `census:` line and the end-of-run `alloc histogram`. The end-of-run memory summary and the `vmcalls` line are always logged. |

The remaining flags (`/SA`, `/SC`, `/SS`) address the GUI and
have no effect in GeoDmsRun. If no threading flags are given, the settings from the registry are used —
the same ones shown in the [[GeoDMS GUI]] under *Tools > Options > Advanced*.

For a reproducible batch run, always set the threading flags explicitly (`/S1 /S2 /S3`), so the run
does not depend on whatever the interactive user last configured.

### item names

- Item paths are resolved **relative to the configuration's root**, which is the desktop root — *not*
  relative to the top-level container in the file. For `container foo { … export { … } }` you write
  `/export`, not `/foo/export`.
- Whole subtrees are allowed: naming a container calculates the container **and all its descendants**.
- Item names never contain spaces, so they never need quotes in `cmd`. In PowerShell they do not need
  quotes either — but see the `@` trap below.
- If an item is not found, or fails to calculate, the run continues with the next item and the exit
  code becomes 1.
- An argument that is not an item path is reported in the same way, with the reason on stderr as
  `Item path '…' is not valid: …`. That includes `/` and an empty argument: they name the root of the
  configuration, not an item in it, so name the items below it (`@list` does take `/`, to list the
  top of the tree). A path that starts with
  a drive letter, such as `C:/Program Files/Git/export` where `/export` was meant, is what Git Bash
  makes of an argument that starts with `/`; setting `MSYS_NO_PATHCONV=1` prevents that.

## item-action commands (`@…`)

GeoDMS Run accepts a set of *action* commands prefixed with `@`. An `@…` command sets the *current
action* and applies to **every item that follows it**, until the next `@…` command. The default
action is `@commit`.

| Command | Effect |
|---|---|
| `@commit` | *(default)* Update the item; if it has a writable storage configured, write the data there. |
| `@statistics` | Update the item, then print the numeric statistics also shown on the GUI's *Statistics* detail page (count, min, max, sum, mean, variance, stddev, #nulls, plus a value/count breakdown for boolean/categorical items). An item that fails to compute raises the exit code to 1, with the reason on stderr; see *exit codes* below. |
| `@file <path>` | Redirect *subsequent* `@statistics` / `@valueinfo` / `@histogram` / `@list` output to `<path>` instead of stdout. Takes the next argument as the file name. Only one output file at a time. A file that cannot be opened, for instance in a folder that does not exist, stops the run with exit code 1, and so does a write that fails. |
| `@checkfunctions` | Type-check every [[function definition\|Function-definition]] in the configuration, including those that nothing references and that the ordinary checker, which runs when a function is applied, therefore never reaches. Reports one line per definition and raises the exit code to 1 if any definition fails. Acts immediately, on the configuration as a whole; it is not tied to the items around it. |
| `@dumpconfig <path>` | Write the loaded configuration back out. The notation follows the extension of `<path>`: `.dms` gives DMS syntax, the same serialization that the GUI's *Configuration* detail page shows, and `.xml` gives the [[XML configuration syntax]], which the reader can read back, so an XML dump round-trips. Useful for round-trip checks and for inspecting how items (functions in particular) are represented. Takes the next argument as the file name. |
| `@valueinfo <row>` | Update the item, then print the [[value info\|ValueInfo]] page for element `<row>`, the same explanation that the GUI shows, as HTML. Takes the next argument as the row number, which then applies to every item that follows. Use it to inspect *why* a value is what it is, in particular why it is null, from a script or a log, without starting the GUI. An item that fails to compute raises the exit code to 1, as for `@statistics`. |
| `@sourcedescr <item>` | Print the [[Source Description\|Detail-pages]] of `<item>`, which says from which storages it is read and to which it is written, in all four modes of that detail page, without starting the GUI. Takes the next argument as the item path and reports it immediately; unlike the item arguments, that item is described, not updated. Use it to find out which files a result depends on, e.g. before deploying a configuration. |
| `@histogram` | *(reserved — not yet implemented; currently prints a placeholder line)* |
| `@list <depth> <item>` | Print one line of JSON per item of the subtree of `<item>`, down to `<depth>` levels below it (0 for the item alone), with the fields `path`, `kind` (`container`, `unit`, `attribute`, `parameter`, `function` or `template`), `value_type`, `domain_unit`, `values_unit`, `expr` and `fail`, the reason the item failed; a field without a value is left out. `/` names the root, so `@list 1 /` lists the top of the tree. Takes the next two arguments and reports immediately; like `@sourcedescr` it describes the items and does not update them: it determines their domain and values units, but calculates no data and writes no storage. An `<item>` that names no item raises the exit code to 1. The `list_items` tool of the [[GeoDMS MCP server\|GeoDMS-MCP-server]] gives its records the same fields. |

Source: `enum class itemCmd` and the parsing loop in
[`run/exe/src/MainRun.cpp`](https://github.com/ObjectVision/GeoDMS/blob/main/run/exe/src/MainRun.cpp).

## exit codes

GeoDmsRun communicates its result through the process exit code — `%ErrorLevel%` in `cmd`,
`$LASTEXITCODE` in PowerShell. **Always check it**; a failed run still ends "normally".

| Code | Meaning |
|---|---|
| `0` | Success. |
| `1` | One or more items were not found, were not valid item paths, or failed to update (or a `@checkfunctions` definition failed). The configuration itself loaded fine. This includes the item of a `@statistics` or `@valueinfo` request that fails to compute: its failure is reported on stderr as `Failure: …`, as for a failed `@commit`. |
| `2` | The configuration could not be read, no arguments were given, an unknown option was passed, or an exception was caught while updating. |
| `3` | Unexpected termination: a failed assertion in a Debug build, or a fatal error in a Release build, which is an error that reached a point in the program where it cannot be handled. The log file then ends with a `FATAL:` block; see *the log file and fatal errors* in [[Command line options\|Command-line-options]]. |
| `-1073741819` | Access violation (`0xC0000005`). Contact Object Vision for support. |
| `-1073740791` | Fatal error (`0xC0000409`). A fatal error that GeoDmsRun handles ends with exit code 3 and a `FATAL:` block in the log, so this code means that the failure happened somewhere that handler does not cover. Report it. |

---

# Running from the Command Prompt (`cmd.exe`)

Quotes are needed around file names, because those may contain spaces. Item names never need quotes.

**1 — Update `/result` in a configuration**

```bat
"C:\Program Files\ObjectVision\GeoDms20.8.0\GeoDmsRun.exe" "C:\prj\test\cfg\stam.dms" /result
```

**2 — Update several items in one run**

```bat
"C:\Program Files\ObjectVision\GeoDms20.8.0\GeoDmsRun.exe" "C:\prj\test\cfg\operator.dms" /Arithmetics/plus/test_attr /Arithmetics/sub/test_attr
```

**3 — Same, with a log file**

```bat
"C:\Program Files\ObjectVision\GeoDms20.8.0\GeoDmsRun.exe" "/LC:\tmp\log.txt" "C:\prj\test\cfg\stam.dms" /result
```

**4 — Force multi-threading levels 1 and 2 on**

```bat
"C:\Program Files\ObjectVision\GeoDms20.8.0\GeoDmsRun.exe" /S1 /S2 "C:\prj\test\cfg\stam.dms" /result
```

**5 — Print statistics for an attribute instead of writing storage**

```bat
"C:\Program Files\ObjectVision\GeoDms20.8.0\GeoDmsRun.exe" "C:\prj\test\cfg\stam.dms" @statistics /results/att
```

**6 — Mix actions on one command line: commit one item, then write statistics of two diagnostic attributes to a file**

```bat
"C:\Program Files\ObjectVision\GeoDms20.8.0\GeoDmsRun.exe" /S1 /S2 /S3 "C:\prj\test\cfg\main.dms" ^
    /results/output_layer ^
    @file "D:\log\diag.txt" @statistics ^
    /results/dbg/coverage /results/dbg/null_count
```

The `@statistics` output reports `Minimum`, `Maximum`, `#Nulls` and (for boolean attributes) the count
of `false` vs `true` — much faster than re-writing a whole GeoPackage or `.fss` just to inspect one column.

The statistics section of [[Detail pages|Detail-pages]] describes how the report counts numeric sequences and their elements.

**7 — Check the exit code**

```bat
"%ProgramPath%" %MT_FLAGS% "%ProjDir%\cfg\main.dms" /WriteBasedata/Generate_Run1
echo ErrorLevel is %ErrorLevel%
if %ErrorLevel% NEQ 0 goto ErrorEnd
```

## batch file (`.cmd`) example

A typical project batch file collects the settings at the top, calls one or more runs, and ends with a
shared error handler.

```bat
REM ========== PARAMETER SETTINGS ================
set geodmsversion=GeoDms20.8.0
set exe_dir=C:\Program Files\ObjectVision\%geodmsversion%
set ProgramPath=%exe_dir%\GeoDmsRun.exe
set LocalDataProjDir=C:\LocalData\RSopen

set MT_FLAGS=/S1 /S2 /S3

set CurrentDir=%CD%
CD ..
set ProjDir=%CD%
CD %CurrentDir%
REM ========= END PARAMETER SETTINGS ===========

REM optional: ask the user what to calculate
set AlleenEindjaar=TRUE
if "%1%" equ "" CHOICE /M "Only calculate the final year, i.e. skip 2030 and 2040?"
if ErrorLevel 2 set AlleenEindjaar=FALSE
if "%1%" equ "N" set AlleenEindjaar=FALSE

REM start from a clean BaseData folder
rmdir %LocalDataProjDir%\Basedata /s /q

set RSL_VARIANT_NAME=BAU
call ..\batch\RunVariantData.cmd

call ..\batch\RunImpl.cmd %ProjDir%\cfg\main.dms /WriteBasedata/Generate_Run1
echo "ErrorLevel is " %ErrorLevel%
if %ErrorLevel% NEQ 0 goto ErrorEnd

goto End

:ErrorEnd
echo "ErrorLevel is " %ErrorLevel%

if %ErrorLevel% == 3 (
 echo ERROR: Unexpected termination after loading %1 to update %2.
)
if %ErrorLevel% == 2 (
 echo ERROR: failed to load %1 or caught exception during updating %2.
)
if %ErrorLevel% == 1 (
 echo ERROR: updating of item %2 in %1 failed.
)
if %ErrorLevel% == -1073741819 (
 echo ERROR: Access Violation. Contact Object Vision for support.
)

echo batch will be aborted after pause because of a detected failure
pause
exit /b %ErrorLevel%

:End
```

## capping the memory of a batch run

A run that needs more memory than the machine has does not fail on its own: Windows keeps
handing out commit until the system itself becomes unstable, and unrelated programs go down
with GeoDMS. A batch file can prevent that **without any cooperation from GeoDmsRun.exe**, by
starting it inside a Windows *Job Object* that carries a `JOB_OBJECT_LIMIT_JOB_MEMORY` limit.
Job membership is inherited, so the limit covers GeoDmsRun and every process it starts (an
[[exec_ec|Exec_ec]] child, for instance): an allocation that would take the job past the cap
fails inside that process, and the rest of the machine is untouched. A launcher that does this,
a `.bat` around a PowerShell script that creates the job and then runs the command line you give
it, is in [#1257](https://github.com/ObjectVision/GeoDMS/issues/1257), together with what was
measured at the cap. Two things to know when using it:

- The cap counts *committed* memory: what the calculations hold in RAM. The tile files in the
  CalcCache and [[MMD]] stores are file-backed and do not count, so a run that leans on those
  needs less budget than its data volume suggests.
- A run that reaches the cap ends with a `memory allocation failed` error on the item,
  whichever allocation crosses it, and the exit code is 1.

---

# Running from PowerShell

PowerShell (5.1 or 7.x) is the modern alternative. The arguments are exactly the same; the shell
syntax is not.

## the four rules

**1 — Call the executable with the call operator `&`.**
A quoted string on its own is just a string; `&` tells PowerShell to execute it.

```powershell
$geoDms = 'C:\Program Files\ObjectVision\GeoDms20.8.0\GeoDmsRun.exe'
& $geoDms 'C:\prj\test\cfg\stam.dms' /result
```

**2 — Quote every argument that starts with `@`.** *(the one real trap)*
In PowerShell `@name` is the **splatting** operator, so a bare `@statistics` is read as "expand the
variable `$statistics` into arguments" — and since that variable normally does not exist, the argument
**silently disappears**. The run then *commits* the item instead of printing its statistics, with no
warning at all. Always write `'@statistics'`, `'@valueinfo'`, `'@file'`, `'@checkfunctions'`, `'@commit'`.

```powershell
# WRONG - @statistics vanishes, the item gets committed instead
& $geoDms $cfg @statistics /results/att

# RIGHT
& $geoDms $cfg '@statistics' /results/att
```

**3 — Check `$LASTEXITCODE`, not `$?`.**
`$LASTEXITCODE` holds the exit code of the last native program. `$?` only says "did it run".

**4 — Keep `/L` first, and glue it to the path.**

```powershell
& $geoDms '/LC:\tmp\log.txt' $cfg /result
```

Paths with spaces are fine inside one quoted string: `'/LD:\my logs\run.log'`.

## examples

**1 — Update `/result` in a configuration**

```powershell
$geoDms = 'C:\Program Files\ObjectVision\GeoDms20.8.0\GeoDmsRun.exe'
& $geoDms 'C:\prj\test\cfg\stam.dms' /result
```

**2 — Update several items in one run**

```powershell
& $geoDms 'C:\prj\test\cfg\operator.dms' /Arithmetics/plus/test_attr /Arithmetics/sub/test_attr
```

**3 — Same, with a log file**

```powershell
& $geoDms '/LC:\tmp\log.txt' 'C:\prj\test\cfg\stam.dms' /result
```

**4 — Force multi-threading levels on, and report the result**

```powershell
& $geoDms /S1 /S2 /S3 'C:\prj\test\cfg\stam.dms' /result
if ($LASTEXITCODE -ne 0) { Write-Error "GeoDmsRun failed with code $LASTEXITCODE" }
```

**5 — Statistics of one attribute, without writing any storage**

```powershell
& $geoDms /S1 /S2 /S3 'C:\prj\test\cfg\stam.dms' '@statistics' /results/some_attribute
```

**6 — Build the argument list first, then splat it**

This is where `@` *is* what you want: `@dmsArgs` expands the array into separate arguments. It keeps
long command lines readable and lets you assemble them conditionally.

```powershell
$dmsArgs = @(
    '/S1', '/S2', '/S3'
    'C:\prj\test\cfg\main.dms'
    '/results/output_layer'
    '@file', 'D:\log\diag.txt'
    '@statistics'
    '/results/dbg/coverage', '/results/dbg/null_count'
)
& $geoDms @dmsArgs
```

**7 — Show live progress on screen *and* keep a readable log**

```powershell
& cmd /c "`"$geoDms`" /S1 /S2 /S3 `"$cfg`" /result 2>&1" | Tee-Object -FilePath 'D:\log\run.log'
```

`cmd /c "... 2>&1"` merges **stderr** into stdout *inside cmd*. That avoids Windows PowerShell 5.1
wrapping every native stderr line as a red `NativeCommandError`. `Tee-Object` then shows the output
live and writes it to a file you can grep afterwards. The progress lines appear while an item is being
computed, also with parallel processing off (see *log lines while a run computes* in
[[Command line options|Command-line-options]]):

```powershell
Select-String -Path 'D:\log\run.log' -Pattern 'Error|Failure|Warning'
```

In PowerShell 7 you can usually drop the `cmd /c` wrapper and redirect directly:

```powershell
& $geoDms /S1 /S2 /S3 $cfg /result 2>&1 | Tee-Object -FilePath 'D:\log\run.log'
```

**8 — Calculate a list of items, one run each, stop at the first failure**

```powershell
$items = '/WriteBasedata/Generate_Run1', '/WriteBasedata/Generate_Run2', '/Export/Maps'
foreach ($item in $items) {
    Write-Host "=== $item ===" -ForegroundColor Cyan
    & $geoDms /S1 /S2 /S3 $cfg $item
    if ($LASTEXITCODE -ne 0) {
        Write-Error "Aborting: $item failed with exit code $LASTEXITCODE"
        break
    }
}
```

**9 — Type-check all function definitions in a configuration**

Handy as a CI / pre-commit gate: it fails on any [[function definition|Function-definition]] that does
not type-check, including ones nothing in the configuration references yet.

```powershell
& $geoDms $cfg '@checkfunctions'
if ($LASTEXITCODE -ne 0) { throw "function definition check failed" }
```

**10 — Ask why one element is null**

Prints the [[value info|ValueInfo]] page for row 181569 of `/JFS_rel` — the trace of arguments and
values behind that one element, including the reason a relational function found nothing to relate.

```powershell
& $geoDms $cfg '@valueinfo' '181569' /JFS_rel
```

The page comes out as HTML. To read it as text, or to grep a batch of rows for the ones that report a
missing relation:

```powershell
foreach ($row in 0..99) {
    $page = & $geoDms $cfg '@valueinfo' "$row" /JFS_rel
    if ($page -match 'no row of .* (refers to this row|has this value)') { "row $row : unrelated" }
}
```

## a reusable PowerShell wrapper

The PowerShell equivalent of the classic `RunImpl.cmd` — one function that runs a config, translates
the exit code into a readable message, and throws on failure so a calling script stops.

```powershell
function Invoke-GeoDmsRun {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)] [string]   $ConfigFile,
        [Parameter(Mandatory)] [string[]] $Item,
        [string]   $GeoDmsVersion = 'GeoDms20.8.0',
        [string]   $LogFile,
        [string[]] $Flags = @('/S1', '/S2', '/S3')
    )

    $exe = Join-Path "C:\Program Files\ObjectVision\$GeoDmsVersion" 'GeoDmsRun.exe'
    if (-not (Test-Path $exe)) { throw "GeoDmsRun not found: $exe" }

    $dmsArgs = @()
    if ($LogFile) { $dmsArgs += "/L$LogFile" }   # /L must stay first
    $dmsArgs += $Flags
    $dmsArgs += $ConfigFile
    $dmsArgs += $Item

    Write-Verbose "& $exe $($dmsArgs -join ' ')"
    & $exe @dmsArgs
    $code = $LASTEXITCODE

    $message = switch ($code) {
        0            { $null }
        1            { "updating of item(s) '$($Item -join ', ')' in $ConfigFile failed" }
        2            { "failed to load $ConfigFile, or an exception was caught while updating" }
        3            { "unexpected termination after loading $ConfigFile" }
        -1073741819  { 'Access Violation. Contact Object Vision for support.' }
        default      { "GeoDmsRun returned $code" }
    }
    if ($message) { throw "GeoDmsRun (exit $code): $message" }

    Write-Host "OK: $ConfigFile $($Item -join ' ')" -ForegroundColor Green
}
```

Usage:

```powershell
Invoke-GeoDmsRun -ConfigFile 'C:\prj\test\cfg\main.dms' `
                 -Item '/WriteBasedata/Generate_Run1' `
                 -LogFile 'D:\log\run1.log' -Verbose
```

## PowerShell notes

- **Windows PowerShell 5.1 vs PowerShell 7 (`pwsh`).** Both work. PowerShell 7 handles native-command
  stderr and argument quoting more predictably; 5.1 is what is preinstalled on every Windows machine.
- **Make failures terminating.** Setting both `$PSNativeCommandUseErrorActionPreference = $true` and
  `$ErrorActionPreference = 'Stop'` (PowerShell 7.3 and later) turns a non-zero exit code from
  GeoDmsRun into a terminating error, so you need not test `$LASTEXITCODE` after every call.
- **Execution policy.** A downloaded `.ps1` may be blocked. Run it once with
  `powershell -ExecutionPolicy Bypass -File .\run.ps1`, or unblock the file with
  `Unblock-File .\run.ps1`.
- **Environment variables** are `$env:ProjDir` in PowerShell, not `%ProjDir%`.
- **Line continuation** is a backtick `` ` `` at end of line, not `^`.

---

## further notes

- **`LocalDataDir`.** Its value is read from the registry key
  `Software\ObjectVision\DMS\LocalDataDir` (default `C:\LocalData`), and can be changed via
  *Tools > Options* in the [[GeoDMS GUI]]. GeoDmsRun prints the value it uses as the first line of its
  output.
- **Logging.** The GUI's logging settings saved in the registry are **ignored** by GeoDmsRun — use the
  `/L` option to enable logging. The log file and standard output receive each line within about a
  second of the time it carries, while the run computes; see *log lines while a run computes* in
  [[Command line options|Command-line-options]].
- **The GUI equivalent.** For an interactive session, see [[User Guide GeoDMS GUI|User-Guide-GeoDMS-GUI]];
  for scripting the GUI itself, see [[Gui scripting]].
