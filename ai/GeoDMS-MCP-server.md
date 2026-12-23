The GeoDMS MCP server gives an AI agent, such as Claude Code or Claude Desktop, GeoDMS as a set of tools: load a configuration, list its tree, add items and change expressions, compute an item, hold intermediate results for the calls that follow, read values, explain a value and write results to an export folder, without a shell and in restricted mode.

# GeoDMS MCP server

`geodms-mcp` is a server of the [Model Context Protocol](https://modelcontextprotocol.io) (MCP), the protocol through which an AI agent calls tools. With it an agent works with GeoDMS configurations through typed tools instead of through a shell. It is the counterpart of the [[GeoDMS AI skills|GeoDMS-AI-skills]], which teach an agent that has a shell to run GeoDmsRun itself.

## sessions

The server keeps each configuration that the agent loads loaded, in a worker process of its own: a Python process that imports the [[geodms module|Python-bindings]] of the GeoDMS installation whose [[GeoDmsRun|User-Guide-GeoDMS-Run]] the server found, and loads the configuration once. Every later call on that configuration goes to the same worker, so that the items the agent adds with `add_item`, the expressions it changes with `set_expr` and the results it holds with `hold_result` are there in the next call. A call on a configuration that is not loaded loads it first; `load_config` loads it afresh, without the added items, and `close_config` ends its worker. The changes live in the worker only: they are not written to the `.dms` file.

A server keeps at most two configurations loaded at a time, or the number that `--max-sessions` gives. A call that would load one more is refused with a message that names the loaded configurations; `close_config` makes room.

Every worker

- runs in [[restricted mode|Restricted-mode]]: it runs no command line, so [[exec_ec|Exec_ec]] fails, also in an item that `add_item` added, and it writes only in a LocalData folder of its own and in the export folder that the server was started with. That also holds for the storage of an item that the requested item depends on: such a call fails with a message that names the storage;
- gets a LocalData folder of its own, which the server makes for the worker and removes after it. The [[LocalDataProjDir|Folders-and-Placeholders]] lies inside it, whatever a `config.ini` beside the configuration names;
- is held to a memory limit, by default 8 GB, for as long as it lives, so that the results it holds count against it. On Windows the memory limit is the commit of the process, held by a job object; on Linux it is the resident memory. Each call is held to a wall-clock limit, by default 300 s; loading the configuration is one call.

A call that reaches a limit returns `LIMIT(commit)`, `LIMIT(memory)` on Linux, or `LIMIT(time)`, with the reason in `limit_note`, and fails.

On Windows the job refuses the allocation that would pass the memory limit, and GeoDMS fails the calculation that asked for it with "memory allocation failed". As a rule the worker then goes on. Rarely, GeoDMS crashes at the limit instead, or hangs until the time limit ends it, which returns `LIMIT(time)`: a small allocation in its own error handling can be refused as well. When the worker goes on, the configuration stays loaded with its added items, changed expressions and held results, and the held results can still be read. But the worker stays at its limit, and from then on GeoDMS refuses every large allocation in it, also after `release_handle`, so a calculation that needs memory fails with the same error. The result of such a later call is as a rule not `LIMIT(commit)`, because Windows reports the limit once per process. Right after the refusal the server has GeoDMS hand the memory that it keeps for reuse back to the operating system; the `session_note` of the call says how much. The `session` record says so under `allocations_refused` with every call, until `load_config` loads the configuration afresh, in a new worker, without the changes and held results of the old one.

At the time limit, and at the memory limit on Linux, the server stops the worker, because the engine cannot be interrupted in the middle of a calculation. After that, or when GeoDMS crashed at `LIMIT(commit)`, the server starts a new worker, loads the configuration again, makes the changes of the agent again, in the order in which they were made, and holds the same items again under the same names, and says so in `session_note`. The added items are there again, but what was calculated before is calculated again when it is asked for, held results included. They come back as `not calculated`, so that the new worker does not reach the same limit before the agent asks for anything, or as `stale` when a change made again after the hold makes them so; each gives the reason in `lost` until a call calculates it again. When the new worker cannot load the configuration or make a change again within the limits, the configuration is closed, and the next call loads it afresh.

Only configurations under the folders named with `--config-root` can be loaded. The server talks to its client over stdio and opens no network port.

## held results

GeoDMS is sure to keep a calculated result only for as long as something holds it, unless the configuration marks the item with [[KeepData|Property]]. A call holds what it reads until it returns, so a result of more than a few values (more than 128 bytes) is usually calculated again by the next call that reads it, also when that call reads it as the input of another item; now and then it outlives the call, but an agent cannot count on that. `hold_result` calculates an item and holds its result in the worker under a name, `h1`, `h2` and so on, until `release_handle` releases it or the configuration is closed. In between, `compute`, `get_values` and `explain_value` of that item, and the calculation of every item from it, use the held result instead of calculating it again. So an agent holds an intermediate result that its later calls build on.

A held result is checked against the configuration at every call. Its state is

- `current` while it is calculated and nothing it depends on changed;
- `stale` once `set_expr` changed the expression of the item or of an item it depends on; the next call that reads it calculates it again;
- `not calculated` when it is held but not calculated, as after a limit that ended its worker, when `lost` gives the reason; the next call that reads it calculates it;
- `failed` when it cannot be calculated, as after a `set_expr` that gives it an expression with an unknown name; `hold_result` and `list_handles` give the reason in `fail`.

So a read of a held result gives the values of the configuration as it is now. `compute`, `get_values` and `explain_value` of a held item return `held`: per handle of that item its state before the call, and whether the call had to calculate it again. An item can be held more than once; each handle is released on its own, and once no handle holds a result, GeoDMS may free it.

The held results count against the memory limit of their configuration. The `session` record of every call lists them with their state, and gives `memory_gb`, what the worker has in memory, next to `max_memory_gb`. `memory_gb` usually stays up after GeoDMS frees a result, so it says how close the worker is to its limit rather than how much the held results take: GeoDMS keeps freed pieces of memory of 8 KB to 1 MB, such as the tiles of a result, for its next calculations, as the page on the [[geodms module|Python-bindings]] describes under keeping a result between calls. It hands part of them back by itself only during a calculation, once the process has allocated 8 GB in pieces of 4 KB or more and the computer runs short of RAM: on Windows when the RAM use passes the [[MemoryFlushThreshold|(Registry) Settings]], on Linux when no more than 12 percent of the RAM is available. `release_handle` has GeoDMS hand all of them back to the operating system right after the release, also those of the released result, and says how much under `freed_bytes`, so that `memory_gb` falls with the release.

## tools

| Tool | Arguments | What it does |
|---|---|---|
| `version` | | the GeoDMS version that the server runs, its configuration folders, its export folder, its limits and the configurations it has loaded |
| `load_config` | `config` | loads the configuration, or loads it afresh, and returns whether it loads, with the errors and warnings of loading it |
| `close_config` | `config` | closes the configuration: its worker ends, with what it calculated, the held results and the items that were added |
| `list_items` | `config`, `item` (default `/`), `depth` (default 1) | one record per item below `item`, down to `depth` levels: its path, kind, value type, domain unit, values unit, expression and the reason it failed, if it did |
| `item_info` | `config`, `item` | the record of one item, with its properties, such as its description and storage, and its [[Source Description\|Detail-pages]]: the storages and items its value comes from |
| `compute` | `config`, `item` | calculates the item and returns its statistics: count, minimum, maximum, sum, mean, number of nulls and the like, as on the Statistics [[detail page\|Detail-pages]]; a container or unit is only updated |
| `get_values` | `config`, `item`, `start` (default 0), `count` (default 100) | calculates an attribute or parameter and returns `count` of its values as text, from row `start` on, at most 1000 per call, and the number of values it has |
| `explain_value` | `config`, `item`, `index` | the [[Value Info\|ValueInfo]] page of one value of the item, as text: its expression and the values it was calculated from |
| `add_item` | `config`, `parent`, `name`, `kind`, `value_type`, `domain`, `values_unit`, `composition`, `expr`, `storage`, `storage_type` | adds an item to the loaded configuration, as if it were written in the `.dms` file, and returns its record |
| `set_expr` | `config`, `item`, `expr` | changes the expression of an item of the loaded configuration and returns its record, with `changed`, and with `ok` whether the item works with it |
| `hold_result` | `config`, `item` | calculates an attribute, parameter or unit and holds its result; returns the handle: its name, item and state, and for an attribute or parameter its number of elements and value type |
| `list_handles` | `config` | the handles of the held results of the configuration, with their state |
| `release_handle` | `config`, `handle` | releases the held result with the name `handle`, such as `h1`, and hands the memory that GeoDMS freed back to the operating system; returns how much under `freed_bytes` |

`config` is the path of a `.dms` file, absolute or relative to the first configuration folder. An item path is written from the root of the configuration, which is not part of the path, as for GeoDmsRun: in `container example { unit<uint32> Road { attribute<float64> flow; } }` the attribute is `/Road/flow`.

`add_item` adds to the container or unit `parent` an item `name` of one of four kinds:

- `container`;
- `unit`, with a `value_type` such as `uint32` for a domain or `float64` for a quantity, and as `expr` for instance `range(uint32, 0, 10)`;
- `attribute`, with a `domain`, the path of the unit whose elements it has values for, and a `value_type` or a `values_unit`, the path of a unit for its values; `composition` is `polygon`, `sequence` or `multipoint` when each value is a list of points;
- `parameter`, one value, with a `value_type` or a `values_unit`.

`expr` is read relative to `parent`, as an expression in a `.dms` file is read relative to the container it is written in. A name that `parent` already has is refused; `set_expr` changes the expression of an item that exists.

GeoDMS takes any expression that `set_expr` gives it, also one with a syntax error, an unknown name, or another value type or domain than the item has. `set_expr` then returns `changed: true` with `ok: false` and the reason, and the item fails, and so does every item calculated from it, until another `set_expr` gives it an expression that works. A new worker after a limit makes such a change again as well. The exception is a cycle through an item that a handle holds, which GeoDMS does not see: `set_expr` returns `ok: true`, and every read of the item ends the worker, also the new worker, which makes the change again. After `release_handle` one more read ends the worker, and from then on a read fails with the recursion.

`storage` exports the item: it is a file name in the export folder, such as `roads.dbf` or `results/roads.dbf`, which the item is written to when it is calculated, as with [[StorageName]] in a `.dms` file. `storage_type` is its [[StorageType]], such as `gdalwrite.vect` for a table or `gdalwrite.grid` for a raster; left empty, GeoDMS chooses one by the extension of the file. For a table, the unit gets the storage and its attributes become the columns. A storage outside the export folder is refused, and so is a storage on a server without an export folder.

Every result carries `ok`, `seconds`, `errors` and `warnings`, from the call that produced it, and `session` with the number of times the configuration was loaded, the number of changes that the server makes again after a limit, the handles of the held results with their state, what the worker has in memory and its memory limit, the process id of the worker, and `allocations_refused` once the memory limit refused an allocation in a worker that went on. It carries `result` with the limit when a limit stopped it, and `session_note` when the call loaded the configuration or started a new worker.

## example

An agent that wants the total flow of a network in `examples/function.dms`, and the same for twice the flow, calls:

```
add_item(config="function.dms", parent="/", name="total_flow", kind="parameter", value_type="float64", expr="sum(Road/flow)")
compute(config="function.dms", item="/total_flow")                    # Sum 750
add_item(config="function.dms", parent="/Road", name="doubled", kind="attribute", value_type="float64", domain="/Road", expr="flow * 2.0")
get_values(config="function.dms", item="/Road/doubled")               # 200, 400, 100, 800
set_expr(config="function.dms", item="/total_flow", expr="sum(Road/doubled)")
compute(config="function.dms", item="/total_flow")                    # Sum 1,500
add_item(config="function.dms", parent="/", name="road_export", kind="unit", value_type="uint32", expr="Road", storage="roads.dbf", storage_type="gdalwrite.vect")
add_item(config="function.dms", parent="/road_export", name="flow_x2", kind="attribute", value_type="float64", domain="/road_export", expr="Road/doubled")
compute(config="function.dms", item="/road_export/flow_x2")           # writes roads.dbf in the export folder
```

The first call loads the configuration; the others use it as it was left.

## installing

The server is the package [geodms-mcp](https://pypi.org/project/geodms-mcp/) on PyPI. It is pure Python and holds no engine: pip does not install the package `geodms` with it, and the server does not use that package. It needs a GeoDMS of the same version, installed by its setup, and a Python for which that GeoDMS has its geodms module: CPython 3.12, 3.13 or 3.14. Pin the version of that GeoDMS:

```
pip install geodms-mcp==<version>
```

PyPI has the full releases only. The wheel of each release, pre-releases included, is also among the assets of its [GeoDMS release](https://github.com/ObjectVision/GeoDMS/releases), as `geodms_mcp-<version>-py3-none-any.whl`, and `pip install` takes that file as well.

pip installs the [MCP Python SDK](https://pypi.org/project/mcp/) from PyPI with it. The command `geodms-mcp` then starts the server. It finds `GeoDmsRun` on the PATH, or else in the installation folder of the GeoDMS of its own version, such as `C:\Program Files\ObjectVision\GeoDms<version>.m`; `--geodmsrun` names another. The geodms module is taken from the folder of that GeoDmsRun, or from the folder above it; the server does not start when neither has the module for the Python that runs it.

## starting it from a client

In Claude Code:

```
claude mcp add geodms -- geodms-mcp --config-root C:/prj/mymodel --export-dir C:/LocalData/mymodel_export
```

In the configuration file of Claude Desktop, `claude_desktop_config.json`:

```json
"mcpServers": {
  "geodms": {
    "command": "geodms-mcp",
    "args": ["--config-root", "C:/prj/mymodel", "--export-dir", "C:/LocalData/mymodel_export"]
  }
}
```

| Option | Meaning |
|---|---|
| `--config-root <folder>` | a folder whose configurations may be loaded; required, and may be given more than once |
| `--export-dir <folder>` | the folder that a configuration may write in, besides the LocalData folder of its worker |
| `--geodmsrun <exe>` | the GeoDmsRun of the GeoDMS to run; the geodms module is taken from its folder |
| `--work-dir <folder>` | where the folder of each worker is made; by default `geodms_mcp` in the temporary folder |
| `--max-commit-gb <n>` | the memory limit of each loaded configuration in GB; 0 switches it off; 8 by default |
| `--timeout-sec <n>` | the wall-clock limit of each call in seconds; 0 switches it off; 300 by default |
| `--max-sessions <n>` | the number of configurations that may be loaded at a time; 2 by default |
| `--keep-work` | keep the folder of each worker, with its log, instead of removing it |

## source

The server is `python/mcp/geodms_mcp` in the [GeoDMS repository](https://github.com/ObjectVision/GeoDMS): `server.py` has the tools, `session.py` keeps a configuration loaded and makes the changes again after a limit, `worker.py` is the worker process and `runner.py` holds a process to its limits. `python/mcp/tests/test_stdio.py` drives the server over stdio, as a client does, and the release test of the setup runs it on the GeoDmsRun and `examples/function.dms` of the build. The `version` tool runs GeoDmsRun; everything else goes through the geodms module, whose `statistics()`, `value_info()`, `source_descr()`, `get_property()`, `kind()` and `take_messages()` give what GeoDmsRun gives with `@statistics`, `@valueinfo`, `@sourcedescr` and `@list`. A held result is a `DataHandle` of the geodms module, which `hold()` gives; the page on the [[geodms module|Python-bindings]] describes it under keeping a result between calls.

## since version

- 20.30.0: the server, with the tools `version`, `load_config`, `list_items`, `item_info`, `compute` and `explain_value`.
- 20.31.0: configurations that stay loaded in a worker between calls, the tools `close_config`, `get_values`, `add_item`, with a storage in the export folder, and `set_expr`, the option `--max-sessions`, and the new worker that makes the changes again after a limit; held results, with the tools `hold_result`, `list_handles` and `release_handle`, and the handles and memory in the `session` record, with `lost` and `allocations_refused`; `changed` in the result of `set_expr`.
- 21.0.0: `release_handle` hands the freed memory back, with `freed_bytes` in its result.
