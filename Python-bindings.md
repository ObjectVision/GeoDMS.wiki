The geodms module embeds the GeoDMS engine in Python: a script loads a configuration, finds its items, changes an expression and reads the calculated values back, in the same process. It is installed from PyPI:

```
pip install geodms
```

```python
import geodms

engine = geodms.Engine()                         # one per process
config = engine.load_config("model.dms")
item = config.const_root().find("/results/total").asDataItem()
item.update()                                    # calculates the item and what it depends on
print(item.get_value_as_float(0))
```

A process has one `Engine` and one loaded configuration at a time; [closing a configuration](#closing-a-configuration) gives the rules. The item path is relative to the root of the configuration, so for a `model.dms` that holds `container model { container results { parameter<float64> total := 1.5 + 2.0; } }` the script prints 3.5.

> The geodms module runs the engine inside the Python process. Exchanging data files between a GeoDMS configuration and a separate Python script is another way to combine the two: write and read tabular data as [[parquet]] (or [[csv]]) and, if needed, let GeoDMS run the script on demand with [[exec_ec]]. [[GeoDMS through Python|GeoDMS-through-Python]] compares the three ways.

## Installation

The package `geodms` on PyPI has wheels for CPython 3.12, 3.13 and 3.14 on 64-bit Windows and on 64-bit Linux with glibc 2.39 or newer, such as Ubuntu 24.04, Debian 13, Fedora 40 and RHEL 10, and pip picks the one that matches the Python that runs it. A wheel holds the engine and the libraries it uses, such as GDAL, PROJ, GEOS and Arrow, together with the GDAL and PROJ data and the GeoDMS library folder, so `import geodms` needs no GeoDMS setup and no change to `sys.path` or `PATH`. The licence texts of the bundled libraries are in the `.dist-info/licenses` folder of the wheel.

On Windows the libraries in the wheel carry names of their own, so that the module can share a process with the GDAL, PROJ and SQLite of QGIS, of another Python package or of a GeoDMS setup, whichever was loaded first. On Linux GDAL, PROJ, GEOS and the libraries they use are linked into the engine libraries themselves, which hide their symbols, so that the engine calls its own copies. There the module shares a process with another GDAL whichever was loaded first: with an osgeo that Python imports in the usual way, before or after geodms, and with a GDAL that is already in the global symbol scope of the process when geodms is imported, as in a program that links GDAL itself or after a library was loaded with `RTLD_GLOBAL`.

The version of the package is the GeoDMS version, and PyPI has the full releases only. To use the engine of a particular release, for a configuration written for it, pin the version:

```
pip install geodms==20.26.0
```

### In the GLOBIO environment

The GLOBIO 4 model runs in a conda environment with GDAL 3.1.4 and CPython 3.9, `globio4env`. For that environment the package `geodms-globio` holds the GLOBIO build of GeoDMS, made with the GDAL, PROJ and GEOS of that environment, for CPython 3.9 on 64-bit Windows. It is imported as `geodms` as well:

```
pip install geodms-globio
```

The wheel carries its own copies of those libraries under names of their own, so a script can import osgeo and geodms in either order, and each uses its own copy of the same GDAL version. Do not install `geodms` and `geodms-globio` in one environment: both install the package `geodms`.

### From a GeoDMS setup

The setups also contain the module, for 64-bit CPython 3.12, 3.13 and 3.14; 3.9 is provided only by the GLOBIO (`.g`) setup. A setup holds one ABI-tagged `geodms` extension per CPython minor, and Python selects the matching file. In the Linux setup it is in the installation folder `/opt/ObjectVision/GeoDms<version>.l`, and adding that folder to `sys.path` is enough. In a Windows setup, add the installation folder to `sys.path`, so that Python finds the module, and put it at the front of `PATH`, so that the engine finds GDAL, which it loads only at its first use:

```python
import os
import sys
geodms_dir = r'C:\Program Files\ObjectVision\GeoDms20.26.0.m'  # the folder of the installed version
sys.path.append(geodms_dir)
os.environ['PATH'] = geodms_dir + os.pathsep + os.environ['PATH']
from geodms import *
```

Imported this way, the engine uses the `gdal.dll` of the setup, and `import geodms` stops with an error when a `gdal.dll` from another folder is already loaded in the process, because the engine would bind to that copy. Import geodms before anything that loads another GDAL, or use the wheel.

The setup does not bundle Python itself. Release builders supply the development installations through `PYTHON312_ROOT`, `PYTHON313_ROOT` and `PYTHON314_ROOT` (and `PYTHON39_ROOT` for the GLOBIO flavour), or the corresponding ABI-specific `*_INCLUDE_DIR` and `*_LIBRARIES` pairs. The Linux build takes the headers of each version from the `python3.XY-dev` package.

## Getting started

The code examples below show how to use the functions of the module: loading a configuration and querying it, [building a configuration in memory](#building-a-configuration-in-memory), [setting parameter values](#setting-parameter-values) and [reading results back](#querying-results-primary-data-access). They use the names of the module without prefix, after:

```python
from geodms import *
```

Retrieving the geodms version:
```python
dms_version = version()
```

Initializing the geodms module:
```python
dms_engine = Engine()
```

## Loading and querying a configuration

Loading a dms configuration:
```python
dms_config = dms_engine.load_config('./prj/config.dms')
```

Get the root item of a loaded dms configuration:
```python
root = dms_config.root()
```

Finding an item in a loaded dms configuration from the root item:
```python
parameters = root.find("/parameters")
```

Testing if the item is found by asserting that it is not null:
```python
if (parameters.is_null()):
    raise Exception(f"Cannot find output item: '/parameters'")
```

Get the name (or full path) of a found item:
```python
item_name      = parameters.name()
item_full_name = parameters.full_name()
```

Get the dms expression of a found item:
```python
item_expr = parameters.expr()
```

Get the value of a property of an item, such as `Descr`, `Label`, `StorageName` or `IntegrityCheck`, as text, and the storages that its value is read from or written to, as the Source Description page lists them:
```python
storage = parameters.get_property('StorageName')  # '' when it is not set
print(parameters.source_descr('read_only'))       # or 'configured', 'write_only', 'all' (the default)
```

`get_property()` raises a `KeyError` for a name that is no property of the item, and `source_descr()` a `ValueError` for another mode.

Iterating over the direct sub-items of a container, with `kind()`, which names what an item is as the `@list` command of GeoDmsRun does: `container`, `unit`, `attribute`, `parameter`, `template` or `function`:
```python
for child in root.sub_items():
    print(child.name(), child.kind())
```

Get the direct suppliers of an item, each with the kind of the relation, to draw a flow chart for example:
```python
for supplier, kind in root.find("/Analysis/Total").suppliers():
    print(kind, supplier.full_name())
```

For this item:
```
attribute<Units/Hectare> Total (Geography/Region) := Forest * Settings/Factor
,	ExplicitSuppliers = "Export"
,	IntegrityCheck    = "Total <= Limit";
```

the loop prints:
```
domain /Geography/Region
values /Units/Hectare
calculation /Analysis/Forest
calculation /Settings/Factor
explicit /Analysis/Export
integrity_check /Analysis/Limit
```

`suppliers()` determines the meta info of the item and does not calculate the item itself. It gives items of the configuration only, no intermediate results of a calculation rule and nothing that comes with GeoDMS, such as the default unit `float64` and the functions of `prelude.dms`. The kinds are:
- `domain` and `values`: the [[domain unit]] and the [[values unit]] of an attribute or a parameter
- `calculation`: an item that the [[calculation rule|Expression]] names, also to the right of an arrow (`region_rel -> name`, see [[lookup]]), in `scope(container, expression)`, and in the arguments of a [[template|Template]] or of a [[for_each]] operator; the template or function that the rule applies is given as well, and so is an item that the body of that function reads from outside its arguments
- `explicit`: an item in [[ExplicitSuppliers]]
- `integrity_check`: an item that the [[IntegrityCheck]] of the item itself names

An item that has more than one kind of relation is given once for each. For an [[indirect expression|Indirect-expression]], a rule that starts with `=`, `suppliers()` gives the items that the rule reads and the items that its result names. An item inside a template has no suppliers; the items of an instance of the template do. An item that the rule of its container makes, such as `org_rel` below a unit with the rule `select_with_org_rel(...)`, has no rule of its own, so it has no suppliers of the kind `calculation`; those of the container are what it is made from. When the meta info of the item failed, `suppliers()` raises an exception with the reason.

An optional argument limits the search to the relations that you need, which saves the work for the others:
```python
item.suppliers(SupplierVisitFlag.DomainValues | SupplierVisitFlag.NamedSuppliers)
```

The members of `SupplierVisitFlag` are:
- `Domain` and `Values`, or `DomainValues` for both: the kinds `domain` and `values`
- `NamedSuppliers`: the kind `calculation`; for a rule that starts with `=`, only the items that its result names
- `ImplSuppliers`: the items that a rule that starts with `=` reads, also with the kind `calculation`. To find them, `suppliers()` evaluates the indirect expression again after the meta info has been determined; leave this member out when you do not need them. Combined with `Checker`, it does the same for an IntegrityCheck that starts with `=`
- `ExplicitSuppliers`: the kind `explicit`
- `Checker`: the kind `integrity_check`

Without the argument, `suppliers()` looks up all of them.

Inspecting an item that failed to calculate:
```python
ok = some_item.update()            # False when the item failed
reason = some_item.fail_reason()   # empty string when the item is valid
```

`update()` of an attribute, a parameter or a unit calculates its data, and that of the suppliers it needs, as a request for the item on the command line of GeoDmsRun with `@statistics` does; it also evaluates the integrity checks and writes what has a storage. For a container, `update()` does only the latter two and calculates nothing else. `update()` does not raise for an item that fails to calculate, which is an outcome of the configuration: it returns `False`, and `fail_reason()` gives the reason, also when the error only shows in the calculation of the data, such as a count that does not match its domain. A read or `hold()` whose calculation fails raises an exception with the reason, and afterwards `fail_reason()` gives that reason too, for the item read and for the supplier whose calculation failed. Every kind of item has `update()`, `update_metainfo()` and `fail_reason()`: a tree item, a unit and a data item.

When `update()` returns, the engine frees a result of more than 128 bytes again, unless something keeps it, and the next read calculates it again; a parameter of a number is smaller and stays. To calculate a large result once and read it many times, [hold the result](#keeping-a-result-between-calls) instead of calling `update()` before the reads.

## Listing the red items of a configuration

The GUI colours an item red when determining its meta info has failed. `update_metainfo()` runs
exactly that step and reports its outcome:

```python
ok = some_item.update_metainfo()   # False when the item failed
if not ok:
    print(some_item.full_name(), some_item.fail_reason())
```

`update_metainfo()` resolves the calculation rule, the domain and values units, the storage and
the sub-items the rule implies, which is everything a configuration error shows up in, and reads no
primary data. `update()` calculates the data of the item and of the suppliers it needs, which
for a raster attribute is a full calculation; that is why a configuration-wide check must use
`update_metainfo()` and not `update()`.

Template bodies are inert and are not meant to be updated at all, so a walker skips them with
`in_template()` (true for a template and for everything inside one; `is_template()` is true for
the template item itself):

```python
def red_items(item):
    if item.in_template():
        return
    if not item.update_metainfo():
        yield item.full_name(), item.fail_reason()
    for child in item.sub_items():
        yield from red_items(child)

for name, reason in red_items(config.const_root()):
    print(f"{name}: {reason}")
```

An item that failed an earlier *calculation* reports `False` here too, exactly as the tree-view
colours it red: its meta info is fine, but the item is not valid.

Change the expression of a found item:
```python
out_dir = root.find("/parameters/input/OutDir")
out_dir.set_expr("path/to/new/out/dir")
```

Update an item:
```python
target_item_fullname = "dms/target/item"
target_item = root.find(target_item_fullname)
if target_item.is_null():
  raise Exception(f"Cannot find output item: {target_item}")

target_item.update()
```

## Closing a configuration

A process has one loaded configuration at a time. A configuration stays loaded for as long as the script holds its `Config` or any item that came from it, so an item can also be used without a variable for the `Config`:

```python
total = dms_engine.load_config('./prj/config.dms').const_root().find('/results/total').asDataItem()
total.update()
print(total.get_value_as_float(0))
```

`close()` closes a configuration and releases its items. In a `with` block the configuration is closed at the end of the block, also when the block ends with an exception:

```python
with dms_engine.load_config('./prj/config.dms') as dms_config:
    total = dms_config.const_root().find('/results/total').asDataItem()
    total.update()
    print(total.get_value_as_float(0))
# here the configuration is closed
```

Every method of an item of a closed configuration, `is_null()` included, raises a `RuntimeError` that says that the configuration has been closed, and so do `root()` and `const_root()` of a closed `Config`. To use the items again, load the configuration again. Closing a configuration also releases the [held results](#keeping-a-result-between-calls) of its items.

`load_config()` and `create_config_root()` refuse to load a configuration while the `Config` of the loaded one still exists, with a message that names `close()`. When only items of the loaded configuration are left, they close it and load the new one, and those items raise from then on. When the interpreter exits, a configuration that is still loaded is closed before Python releases the remaining objects. That happens in an `atexit` handler that `import geodms` registers, so a handler that the script registers after the import still finds its items usable, and one that it registers before the import finds them closed.

A `Config` and its items keep the `Engine` alive. A process has one `Engine` at a time; a new one can be made once the previous `Engine`, its configurations and their items are all gone.

## Building a configuration in memory

Instead of loading a `.dms` model script, a configuration can be built from scratch in Python. Start from an empty configuration root:

```python
engine = Engine()
config = engine.create_config_root('demo')   # an empty in-memory configuration
root   = config.root()
```

Add sub-containers, units, attributes and parameters:

```python
# a sub-container
data = root.add_container('data')

# a domain unit of a basic value type, sized by an expression. A domain's element
# count comes from its calculation rule; range(uint32, 0, n) defines an n-element domain.
entities = root.create_unit('Entity', 'uint32')
entities.set_expr('range(uint32, 0, 5)')

# an attribute over that domain, with a values unit of a basic value type
value = data.add_attribute('value', entities.asConst(), 'float64')

# an attribute with an explicit domain unit, values unit and value composition
geometry = data.add_data_item('geometry', point_domain, point_values, ValueComposition.Polygon)

# a parameter (Void domain) of a basic value type
nr_entries = root.add_param('nrEntries', 'uint32')
```

Attach a storage manager (e.g. to read a source file), or force in-memory / calculator-only operation:

```python
src = root.add_container('src')
src.set_storage_manager('path/to/source.gpkg', 'gdal.vect', read_only=True)

derived.disable_storage()
```

Define derived items purely by an expression, exactly as in a model script:

```python
doubled = data.add_attribute('doubled', entities.asConst(), 'float64')
doubled.set_expr('value * 2.0')

total = root.add_param('total', 'float64')
total.set_expr('sum(data/value)')   # names resolve as in a model script, here from the root
```

The `Engine` also exposes the shared default unit of a basic value type (handy as a values unit) and the `Void` unit (the domain of every parameter):

```python
f64  = engine.default_unit('float64')
void = engine.void_unit()
```

## Setting parameter values

Parameters (items with a `Void` domain) can be assigned a value directly:

```python
nr_entries.set_param_int(5)
pi    = root.add_param('pi', 'float64');  pi.set_param_float(3.14159)
greeting = root.add_param('greeting', 'string'); greeting.set_param_str('hello from python')

print(pi.get_param_float())   # 3.14159
```

## Querying results (Primary Data Access)

The values of an item are read through the Primary Data Access functions, which a `DataItem` and a `MutableDataItem` both have. A reader calculates the item when it needs to, and raises a `RuntimeError` when that fails. `asDataItem()` gives a `DataItem` on an item of `config.const_root()` and a `MutableDataItem` on an item of `config.root()`; the builders, such as `add_attribute()`, also return a `MutableDataItem`, which writes values as well.

```python
result = config.const_root().find('/data/doubled')

di = result.asDataItem()
print(di.size())                      # number of values (= domain unit count)
print(di.get_value_as_float(0))       # a single value, by index
print(di.get_values_as_float_list())  # all values as a python list
print(di.get_values_as_int_list())    # all values, converted to int
print(di.get_value_as_str(0))         # a value as text, for any value type: '2' for the value 2.0

# the same readers on the item that a builder returned
print(doubled.get_values_as_float_list())
print(greeting.get_value_as_str(0))   # 'hello from python'
```

Writing primary data into a fresh in-memory attribute is done in bulk; the list length
should equal the domain element count:

```python
value.set_values_from_float_list([1.0, 2.0, 3.0, 4.0, 5.0])
value.set_values_from_int_list([1, 2, 3, 4, 5])
```

The list must hold exactly one value per domain element: a list of another length is an error. The values are written tile by tile, so a domain of more than one tile is filled as well.

A data item also exposes its domain and values unit, and the unit its entity count / numeric range:

```python
dom = di.domain_unit()
print(dom.value_type_id(), dom.count())   # e.g. ValueTypeId.UInt32 5
print(di.values_unit().value_type_id())   # e.g. ValueTypeId.Float64
print(di.values_unit().value_type_id().name)  # 'Float64'
print(di.values_unit().value_type())          # 'float64', as a configuration writes it
```

`statistics()` calculates a data item and returns what the Statistics page shows of it, as a dict of names and texts, the numbers with the thousand separator of that page, and `value_info(i)` returns the [[Value Info|ValueInfo]] page of the value with index `i`, as HTML: the expression of the item and the values it was calculated from.

```python
stats = di.statistics()   # {'ValuesType': 'float64', 'Count': '5', ..., 'Sum': '1,500', ...}
page = di.value_info(3)
```

`statistics()` raises a `RuntimeError` with the reason when the item fails, and `value_info()` an `IndexError` for an index outside the domain.

## Keeping a result between calls

GeoDMS is sure to keep a calculated result of more than 128 bytes only while something holds it, unless the configuration marks the item with [[KeepData|Property]], and a reader holds it only while it reads. So a read of such a result usually calculates it again, and so does a read of an item that is calculated from it: reading two values of a sorted attribute, one after the other, usually sorts twice. Now and then a result outlives the read that calculated it, so a script can count neither on a second calculation nor on its absence; to be sure that a result stays, hold it. `hold()` calculates an item and holds its result in a `DataHandle`, until `release()` releases it, the `with` block of the handle ends or the configuration is closed. In between, the reads of the item, and the calculation of every item from it, use the held result.

```python
with dms_engine.load_config('./prj/config.dms') as config:
    root = config.root()
    sorted_flow = root.find('/data/sorted_flow').asDataItem()
    handle = sorted_flow.hold()                     # sorts once
    print(sorted_flow.get_value_as_float(0))        # reads the held result
    print(sorted_flow.get_value_as_float(1))        # and again, without sorting
    total = root.find('/data/total_sorted_flow').asDataItem()
    print(total.get_value_as_float(0))              # calculated from the held result
    handle.release()
```

`state()` of the handle says whether the held result is the result of the configuration as it is now:

- `'current'`: it is calculated and nothing it depends on changed;
- `'stale'`: `set_expr()` changed the expression of the item or of an item it depends on; the next read calculates it again, and `refresh()` does so at once;
- `'not calculated'`: it is held but not calculated, as after `hold(calculate=False)`; the next read calculates it, and from then on it is held;
- `'failed'`: it cannot be calculated, as after a `set_expr()` that gives it an expression with an unknown name; `fail_reason()` of the item gives the reason;
- `'released'`: the handle holds nothing any more; `release_reason()` says whether `release()`, the end of its `with` block or the closing of the configuration released it.

A handle in a `with` block is released at the end of the block, also when the block ends with an exception:

```python
with sorted_flow.hold() as handle:
    print(sorted_flow.get_value_as_float(0))
# here the handle is released
```

An item can be held by more than one handle. Each handle is released on its own, and the result stays for as long as one of them holds it; each handle adds one to `interest_count()`. A handle that Python deletes, because no variable refers to it any more, releases its result as `release()` does, so `sorted_flow.hold()` without keeping the handle holds nothing after the call. A held result takes memory for as long as it is held. `hold()` raises a `TypeError` for a container, an item in a template and a default unit of the engine, and a `RuntimeError` with the reason for an item that cannot be calculated; then it holds nothing. The [[GeoDMS MCP server|GeoDMS-MCP-server]] holds results this way for the calls of an AI agent.

The memory of a freed result is not handed back to the operating system. The engine keeps every tile buffer from 8 KB to 1 MB that a calculation frees, for the next calculation, until the process ends; only during a calculation, while the RAM of the machine runs short, does it give part of it back by itself. So a process that keeps a configuration loaded holds, between calls, about the memory of the tiles of its largest calculation so far, also when it holds no result. `release_free_memory()` hands that memory back and returns how many bytes that was; held results stay. The next calculation then takes the memory it needs from the operating system again, which costs it some time.

## Extending a loaded configuration

A loaded configuration is extended as a configuration in memory is built: the builders of `MutableTreeItem` add items to `config.root()` or to an item found in it, and `set_expr()` changes the expression of an item, also of one that the `.dms` file defined. An expression is read relative to the container its item is in, as in a model script. What depends on a changed item is calculated again when it is asked for, and nothing is written to the `.dms` file. This is how the [[GeoDMS MCP server|GeoDMS-MCP-server]] lets an AI agent add items from call to call. With `examples/function.dms` of a GeoDMS setup, whose unit `Road` has an attribute `flow` with the values 100, 200, 50 and 400:

```python
with dms_engine.load_config('C:/Program Files/ObjectVision/GeoDms20.31.0.m/examples/function.dms') as config:
    root = config.root()
    total = root.add_param('total_flow', 'float64')
    total.set_expr('sum(Road/flow)')
    print(total.statistics()['Sum'])            # '750'

    road = root.find('/Road')
    doubled = road.add_attribute('doubled', road.asUnitItem().asConst(), 'float64')
    doubled.set_expr('flow * 2.0')
    print(doubled.get_values_as_float_list())   # [200.0, 400.0, 100.0, 800.0]

    total.set_expr('sum(Road/doubled)')
    print(total.statistics()['Sum'])            # '1,500'
    print(take_messages())                      # the warnings and errors since the previous call
```

## API reference

### module geodms
- `version()` → `str`: the GeoDMS version string
- `take_messages()` → `list` of `(severity, text)`: the warnings and errors that the engine reported since the previous call, oldest first, and forgets them. The severity is `'C'` (a deprecation, such as a mix-up of cases), `'W'` (a warning), `'E'` (an error), `'F'` (a fatal error) or `'D'` (an error that the GUI shows in a dialog); a message of more than one line is one text. The module keeps the last 1000 messages between two calls; when more came, the first entry says how many earlier ones were dropped.
- `release_free_memory()` → `int`: hand back to the operating system the memory of the tile buffers that the engine freed and keeps for the next calculation, and return how many bytes that was; results that a `DataHandle` holds stay (see [keeping a result between calls](#keeping-a-result-between-calls))
- `ValueComposition`, an enum: `Single`, `Polygon`, `Sequence`, `MultiPoint`
- `SupplierVisitFlag`, an enum of the relations that `suppliers()` looks up, which `|` combines: `Domain`, `Values`, `DomainValues`, `NamedSuppliers`, `ImplSuppliers`, `ExplicitSuppliers`, `Checker`
- `ValueTypeId`, an enum of value types: `Float64`, `Float32`, `UInt32`, `Int32`, `UInt16`, `Int16`, `UInt8`, `Int8`, `UInt64`, `Int64`, `Bool`, `UInt4`, `SPoint`, `WPoint`, `IPoint`, `UPoint`, `FPoint`, `DPoint`, `String`, `Void`, `Unknown`

### class Engine
The engine of the process. Constructing it also
registers a message callback that prints GeoDMS diagnostics (warnings, calculation errors)
to `stderr`, so failures are visible rather than silently yielding undefined values. Every method of the module prints the messages that it caused before it returns, and keeps the warnings and errors among them for `take_messages()`.
- `Engine()`: construct; a process has one `Engine` at a time
- `load_config(config_file_name)` → `Config`: load a `.dms` configuration, one at a time, as [closing a configuration](#closing-a-configuration) describes; a relative name, with or without a folder part, is relative to the current folder of the process
- `create_config_root(name)` → `Config`: create an empty in-memory configuration, under the same rule
- `default_unit(value_type)` → `UnitItem`: the shared default unit of a basic value type
- `void_unit()` → `UnitItem`: the `Void` unit (domain of parameters)

### class Config
- `root()` → `MutableTreeItem`: the (mutable) root item
- `const_root()` → `ConstTreeItem`: a read-only root item
- `close()`: close the configuration, after which every method of its items raises; closing a closed configuration does nothing
- `with engine.load_config(path) as config:` closes the configuration at the end of the block

### class ConstTreeItem and MutableTreeItem
An item in the tree.
- `is_null()` → `bool`
- `find(item_path)` → tree item: look up an item by path
- `name()` → `str`, `full_name()` → `str`, `expr()` → `str`, `descr()` → `str`
- `sub_items()` → `list`, `parent()` → tree item, `fail_reason()` → `str`
- `update()` → `bool`: calculate the data of an attribute, a parameter or a unit, evaluate the integrity checks and write what has a storage, for a container only the latter two; `False` for a failed item, whose reason `fail_reason()` then gives
- `update_metainfo()` → `bool`: determine the meta info without calculating; `False` for a failed item, whose reason `fail_reason()` then gives
- `hold(calculate=True)` → `DataHandle`: calculate an attribute, a parameter or a unit and hold its result, as [keeping a result between calls](#keeping-a-result-between-calls) describes; with `calculate=False` it holds the result from the first read on
- `in_template()` → `bool`, `is_template()` → `bool`: `in_template()` is true for a template and for every item inside one
- `kind()` → `str`: what the item is, as the `@list` command of GeoDmsRun names it: `container`, `unit`, `attribute`, `parameter`, `template` or `function`
- `get_property(name)` → `str`: the value of a property of the item as text, empty when it is not set; a `KeyError` for a name that is no property of the item
- `source_descr(mode='all')` → `str`: the storages that the value of the item is read from or written to, as the Source Description page lists them; `mode` is `'configured'`, `'read_only'`, `'write_only'` or `'all'`
- `suppliers(relations=None)` → `list`: the items that the item refers to directly, as tuples `(item, kind)`, where `kind` is `'domain'`, `'values'`, `'calculation'`, `'explicit'` or `'integrity_check'`; `relations`, a member of `SupplierVisitFlag` or a combination with `|`, limits the search, as [loading and querying a configuration](#loading-and-querying-a-configuration) describes; a `ConstTreeItem` gives read-only items and a `MutableTreeItem` mutable ones
- `isDataItem()` / `asDataItem()`: test / cast to a data item, a `DataItem` from a `ConstTreeItem` and a `MutableDataItem` from a `MutableTreeItem`
- `isUnitItem()` / `asUnitItem()`: test / cast to a unit item

`asDataItem()` and `asUnitItem()` raise an exception, on both the read-only and the mutable tree item, for an item of another kind and for the null item that `find()` returns for a name that does not exist. Test with `isDataItem()`, `isUnitItem()` or `is_null()` first where either can happen.

`ConstTreeItem` additionally exposes `first_subitem()` and `next()` for tree traversal.
`MutableTreeItem` additionally exposes:
- `set_expr(str)`, `set_descr(str)`, `asConst()`
- `add_container(name)` → `MutableTreeItem`
- `create_unit(name, value_type)` → `MutableUnitItem`
- `add_data_item(name, domain, values, vc=ValueComposition.Single)` → `MutableDataItem`
- `add_attribute(name, domain, values_value_type)` → `MutableDataItem`
- `add_param(name, values_value_type)` → `MutableDataItem`
- `set_storage_manager(storage_name, storage_type, read_only=True)`, `disable_storage()`

A builder that cannot make its item raises a `RuntimeError` with the message of GeoDMS, such as for a name with a character that an item name cannot have, or for a name that the parent already gives to an item of another kind.

### class UnitItem and MutableUnitItem
- `is_null()`, `name()`, `full_name()`, `value_type_id()` → `ValueTypeId`, `value_type()` → `str`: the value type as a configuration writes it, such as `'uint32'` or `'fpoint'`
- `update()` → `bool`, `update_metainfo()` → `bool`, `fail_reason()` → `str`, `hold(calculate=True)` → `DataHandle`, as on a tree item
- `count()` → `int`: the number of elements; 0 for a unit of a float value type, which has no countable elements
- `get_range()` → `(begin, end)`: the range of a unit of an integer, float or bit value type, as two floats, also when nothing has used the unit yet. For a unit of another value type, such as `fpoint` or `void`, it raises a `TypeError`.
- `MutableUnitItem`: `set_expr(str)` (e.g. `'range(uint32, 0, n)'` to size a domain), `set_count(n)`, `set_range(begin, end)`, `asConst()`. `set_count(n)` gives a domain unit of value type `uint8`, `uint16`, `uint32` or `uint64` the range [0, n), as the [[NrofRows]] property does in a model script, and `set_range(begin, end)` gives a unit of an integer or float value type the range [begin, end), as the [[range property|Range]] does. Either raises a `TypeError` that names the unit and its value type for a unit of another value type, such as `set_count` on an `int32` or `float64` unit and `set_range` on a `bool` unit.

### class DataItem
- `is_null()` → `bool`
- `name()`, `full_name()`
- `domain_unit()` / `values_unit()` → `UnitItem`, `value_composition()`
- `size()` → `int`
- `update()` → `bool`, `update_metainfo()` → `bool`, `fail_reason()` → `str`, `hold(calculate=True)` → `DataHandle`, as on a tree item
- `get_value_as_float(i)`, `get_value_as_int(i)`: the value at index `i`, converted to `float` or `int`
- `get_values_as_float_list()`, `get_values_as_int_list()`: all values, converted
- `get_value_as_str(i)` → `str`: the value at index `i` as text, for an attribute of any value type: `'2.5'` for the float64 value 2.5, `'25000'` for the int32 value 25000, without a thousand separator. `LockAndGetStringValue(i)` is the same function under its older name.

- `statistics()` → `dict`: calculates the item and returns its statistics, names and values as text, as the Statistics page shows them; a `RuntimeError` with the reason when the item fails
- `value_info(i)` → `str`: the Value Info page of the value at index `i`, as HTML

The index `i` counts from 0 within the domain of the attribute, and a parameter has the single index 0. An index outside the domain raises an `IndexError`, as it does for a Python sequence. A reader of an item that failed, such as an item whose [[IntegrityCheck]] is not met or whose calculation fails, raises a `RuntimeError` with the reason that `fail_reason()` gives, as `statistics()` does, instead of returning a value.

### class MutableDataItem
- the readers of `DataItem`: `get_value_as_float(i)`, `get_value_as_int(i)`, `get_value_as_str(i)`, `get_values_as_float_list()`, `get_values_as_int_list()`, `statistics()` and `value_info(i)`
- `asDataItem()` → `DataItem`: the read-only view of the same item; `domain_unit()`, `values_unit()`, `value_composition()`, `size()`, `name()`, `full_name()`, `update()`, `update_metainfo()`, `fail_reason()`, `set_expr(str)`
- `set_values_from_float_list(list)`, `set_values_from_int_list(list)`: write primary data (list length = domain element count)
- `set_param_float(v)`, `set_param_int(v)`: set the value of a parameter of an integer, float or bit value type; `set_param_str(v)`: set the value of a parameter of value type `string`; `get_param_float()`. On a parameter of another value type, or on an attribute with more than one element, a setter raises a `TypeError` that names the item, and the item keeps the value it had.
- `hold(calculate=True)` → `DataHandle`, as on a tree item

### class DataHandle
A held result, which `hold()` of a tree item, a unit or a data item returns.
- `item()` → `ConstTreeItem`: the held item; a `RuntimeError` once the handle is released
- `full_name()` → `str`: the path of the held item
- `is_held()` → `bool`: `False` once the handle is released
- `state()` → `str`: `'current'`, `'stale'`, `'not calculated'`, `'failed'` or `'released'`, as [keeping a result between calls](#keeping-a-result-between-calls) describes; `is_current()` → `bool`: whether it is `'current'`
- `refresh()` → `bool`: calculate the result again when it is not current; `True` when it did
- `release()`: release the result; releasing a released handle does nothing
- `release_reason()` → `str`: what released the handle, empty while it holds
- `interest_count()` → `int`: the interest count of the held item, to which each handle adds one; 0 once released
- `with item.hold() as handle:` releases the handle at the end of the block

### example usage

Adapted from `python/tst/UnitTests.py`, which with the option `--installed` tests the module installed by pip, and otherwise the module in the build folder `bin\Release\x64`, which it adds to `sys.path` and `PATH` as for a setup:

```python
from geodms import *

# initialise the engine and load a configuration
engine = Engine()
config = engine.load_config('basic_data_test.dms')

# navigate the item tree from the root
root = config.root()
param_item = root.find("/parameters/test_param")
print(param_item.is_null())     # False if found

# change an expression and (re)calculate a dependent result
param_item.set_expr("3b")
result_item = root.find("/export/IntegerAtt")
result_item.update()            # updates the item and writes its storage, if configured
```

A complete in-memory example (build a configuration without a model script and read
results back) is available in `python/tst/InMemoryConfig.py`.

## since version

- [15.0.1](https://github.com/ObjectVision/GeoDMS/releases/tag/v15.0.1): the geodms module, with the bindings that load a configuration and query it.
- 20.5.0: building a configuration in memory, setting parameter values and Primary Data Access, with `ValueTypeId`, `create_config_root()`, `default_unit()`, `void_unit()`, `const_root()`, `full_name()`, `descr()`, `sub_items()`, `parent()`, `fail_reason()`, the building methods of `MutableTreeItem`, the classes `UnitItem`, `MutableUnitItem` and `MutableDataItem`, and the members of `DataItem` other than `is_null()`, `name()` and `LockAndGetStringValue()`.
- 20.23.1: `update_metainfo()`, `in_template()` and `is_template()`; `fail_reason()` on an item that has not failed; the exception of `asDataItem()` and `asUnitItem()` for an item of another kind or a null item; and `set_values_from_float_list()` and `set_values_from_int_list()` on a domain of more than one tile.
- [20.26.0](https://pypi.org/project/geodms/20.26.0/): the wheels on PyPI, `pip install geodms`. In the wheels of 20.26.0, `import geodms` stops with an error when a `gdal.dll` from another folder, such as that of a GeoDMS setup, is already loaded; import geodms first.
- 20.29.0: a wheel shares the process with a `gdal.dll` that was loaded before it; `close()` and the `with` block of `Config`, and an item that keeps its configuration loaded without a variable for the `Config`.
- 20.30.0: the readers of `DataItem` on a `MutableDataItem`, `get_value_as_str()` for every value type, and a range of `set_count()` and `set_range()` that the unit keeps when it is used. In an earlier version, size a domain with `set_expr('range(uint32, 0, n)')`.
- 20.30.0: `get_range()` of a unit that nothing has used yet, the `TypeError` of `set_count()`, `set_range()` and `get_range()` for a unit of another value type, the `IndexError` of a reader, and the messages of a method before it returns.
- 20.30.0: the result of `update()`, `update()` on a unit, `update_metainfo()` and `fail_reason()` on a unit and a data item, the `TypeError` of `set_param_float()`, `set_param_int()` and `set_param_str()`, and the `RuntimeError` of a builder that cannot make its item.
- 20.30.0: the wheels for Linux, the module in the Linux setup, and the package `geodms-globio` for the GLOBIO environment.
- 20.31.0: `take_messages()`, `kind()`, `get_property()` and `source_descr()` on a tree item, `value_type()` on a unit, and `statistics()` and `value_info()` on a data item.
- 20.31.0: `hold()` on a tree item, a unit and a data item, the class `DataHandle`, and `release_free_memory()`.
- 20.31.0: the calculation of the data of an attribute, a parameter or a unit by `update()`, and the `RuntimeError` of a reader of an item that failed. In an earlier version, `update()` of such an item calculated nothing but its integrity checks, and returned `True` for an item whose data could not be calculated.
- 21.1.0: `suppliers()` on a tree item, and `SupplierVisitFlag`.
