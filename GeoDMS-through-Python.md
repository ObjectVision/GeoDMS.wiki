GeoDMS and Python can be combined in three different ways. Which one fits best depends on who is "in charge" (Python or the GeoDMS) and on whether the two need to share data in-process or through data files.

| # | Architecture | Who drives | Data exchange |
|---|--------------|------------|---------------|
| 1 | [Run the GeoDMS as a separate process from Python](#1-run-the-geodms-as-a-separate-process-from-python) | Python | data files (the GeoDMS reads/writes its configured storages) |
| 2 | [Run Python as a separate process from within the GeoDMS](#2-run-python-as-a-separate-process-from-within-the-geodms) | GeoDMS | data files ([[parquet]] / [[csv]]) |
| 3 | [Use the GeoDMS Python bindings (in-process)](#3-use-the-geodms-python-bindings-in-process) | Python | in-process, through the `geodms` module |

## 1. Run the GeoDMS as a separate process from Python

Python orchestrates the workflow and calls the command line tool **[[GeoDMSRun|GeoDMSRun]]** (`GeoDmsRun.exe`) to let the GeoDMS update one or more items of a configuration. The GeoDMS reads its inputs and writes its results to the files/databases configured as storages (see [[Data Source]]); Python reads those results back.

This requires no GeoDMS-specific Python code and keeps the two processes fully isolated.

```python
import subprocess

exit_code = subprocess.call([
    r"C:\Program Files\ObjectVision\GeoDms\GeoDmsRun.exe",
    r"/L", r"C:\tmp\run.log",          # write a log file
    r"C:\prj\my_project\cfg\model.dms", # the configuration
    r"/export/result"                   # the item (path relative to the desktop root) to update
])

if exit_code != 0:
    raise RuntimeError(f"GeoDmsRun failed with exit code {exit_code}")

# now read the file that /export/result was configured to write (e.g. a .parquet or .csv)
```

See [[GeoDMSRun|GeoDMSRun]] and [[User Guide GeoDMS RUN|User Guide GeoDMS RUN]] for the available command line options.

## 2. Run Python as a separate process from within the GeoDMS

The GeoDMS drives the workflow: it writes an input file, starts a Python script on it, and reads the script's output back — all triggered automatically the moment the output item is requested. This is useful when a calculation is easier (or only possible) in Python, but it should fit transparently inside a GeoDMS configuration.

The mechanism combines three features:

1. write the input as a typed, fast [[parquet]] file (see [[parquet]]);
2. start the script with [[exec_ec]], capturing its [ExitCode](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--0-499-);
3. read the output, with the ExitCode woven into the output [[StorageName]] so the read waits until the script has finished.

A worked end-to-end example (write input → run script → read output) is documented on the [[exec_ec]] page. The conditional, lazy triggering of such a script — only running it when its result is actually needed — is described on the [[Indirect-expression|Indirect-expression]] page.

Relevant pages:

- [[exec_ec]] — start the script and gate the read on its ExitCode
- [[parquet]] — exchange typed tabular data with Python (pandas / pyarrow), and relate the imported domain back to an existing domain
- [[Indirect-expression|Indirect-expression]] — only calculate (and run) what is needed

## 3. Use the GeoDMS Python bindings (in-process)

The GeoDMS ships a `geodms` Python module (`PyDms.pyd`) that embeds the GeoDMS engine **inside** the Python process. Python can then load a configuration, navigate the item tree, change expressions, update items and read values back without starting a separate process. See [[Python Bindings|Python-bindings]] for installation and version notes.

> The bindings are a work in progress; the exposed set of functionality is still limited and aimed at orchestrating and inspecting a configuration rather than streaming bulk data.

### exposed module, classes and functions

The currently exposed API (from `python/dll/src/Bindings.cpp`):

**module `geodms`**
- `version()` — the GeoDMS version string

**class `Engine`** — the single engine instance for the process
- `Engine()` — construct (only once per process)
- `load_config(config_file_name)` → `Config` — load a `.dms` configuration

**class `Config`** — a loaded configuration
- `root()` → `MutableTreeItem` — the root item

**class `ConstTreeItem`** / **class `MutableTreeItem`** — an item in the tree
- `is_null()` → `bool`
- `find(item_path)` → tree item — look up an item by path
- `name()` → `str`
- `expr()` → `str` — the (calculation rule) expression
- `update()` — calculate/update the item (and its storage, if configured)
- `isDataItem()` / `asDataItem()` — test / cast to a `DataItem`
- `isUnitItem()` / `asUnitItem()` — test / cast to a unit item

`ConstTreeItem` additionally exposes `first_subitem()` and `next()` for tree traversal.
`MutableTreeItem` additionally exposes `set_expr(str)` to change an item's expression and `asConst()` to get a read-only view.

**class `DataItem`**
- `is_null()` → `bool`
- `LockAndGetStringValue(i)` → `str` — read the value at index `i` as a string

### example usage

Adapted from `python/tst/UnitTests.py`:

```python
import os
import sys

# make the geodms module and its dependencies (e.g. gdal.dll) findable
geodms_path = os.path.abspath('../../bin/Release/x64')
sys.path.append(geodms_path)
os.environ['PATH'] += os.pathsep + geodms_path

from geodms import *

# initialise the engine and load a configuration
engine = Engine()
config = engine.load_config('basic_data_test.dms')

# navigate the item tree from the root
root = config.root()
param_item = root.find("/parameters/test_param")
print(param_item.is_null())     # False if found

# find returns a null item for non-existent paths
missing = root.find("/does/not/exist")
print(missing.is_null())        # True

# change an expression and (re)calculate a dependent result
param_item.set_expr("3b")
result_item = root.find("/export/IntegerAtt")
result_item.update()            # updates the item and writes its storage, if configured
```

## see also

- [[GeoDMSRun|GeoDMSRun]]
- [[exec_ec]]
- [[parquet]]
- [[Indirect-expression|Indirect-expression]]
- [[Python Bindings|Python-bindings]]
