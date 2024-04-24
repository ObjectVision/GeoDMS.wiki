_Note that the geodms bindings are a work in progress and currently only available for python versions 3.9.xx._

GeoDMS [version 15.0.0](https://github.com/ObjectVision/GeoDMS/releases/tag/v15.0.0b) introduces the **geodms** module for python. This document describes through code examples how to use the currently exposed set of geodms functionalities.

### Import the geodms module
In order to import the geodms module in python make sure the installation folder is added to your path so that the module can be found:
```python
import sys
sys.path.append('path/to/dms/installations/GeoDms15.0.0/')
from geodms import *
```

### GeoDMS Version
Retrieving the geodms version:
```python
dms_version = version()
```

