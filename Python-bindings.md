_Note that the geodms bindings are a work in progress and currently only available for python versions 3.9.xx._

GeoDMS [version 15.0.0](https://github.com/ObjectVision/GeoDMS/releases/tag/v15.0.0b) introduces the **geodms** module for python. This document describes through code examples how to use the currently exposed set of geodms functionalities.

In order to import the geodms module in python make sure the installation folder is added to your path so that the module can be found:
```python
import sys
sys.path.append('path/to/dms/installations/GeoDms15.0.0/')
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

Loading a dms configuration:
```python
dms_config = dms_engine.load_config('path/to/dms/config.dms')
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

Get the name of a found item:
```python
item_name = parameters.name()
```

Get the dms expression of a found item:
```python
item_expr = parameters.expr()
```

Change the expression of a found item:
```python
out_dir = root.find("/parameters/input/OutDir")
out_dir.set_expr("path/to/new/out/dir")
```

Update an item:
```python
target_item_fullname = "dms/target/item"
target_item = root.find(target_item_fullname)
if example_output.is_null():
  raise Exception(f"Cannot find output item: {target_item}")      
  example_output.update()
```



