

This module defines IO control functions.
Frequently-used functions are documented below:

## Functions

```python
from seqlbtoolkit.io import (
    set_logging,
    logging_args,
    save_json
)
```

---
### `set_logging`(*log_dir*: Optional[str] = None)

Setup logging informatoin format as `%(asctime)s - %(levelname)s - %(name)s -   %(message)s`.
For example, in `example.log`:
```
"12/31/1999 23:59:59 - INFO - seqlbtoolkit.io - <logging information>"
```

**Arguments**
- `log_dir`: Defines where on disk to save the log file.
If left as `None` or set as `"null"`, the logger will only print out logging information in terminal without saving it into logging files.

**Returns**
- None

---
### `logging_args`(*args*)

Printing out model arguments into logs.

**Arguments**
- `args`: Model arguments.
Can be any classes with member attributes not starting with `__` or `_` defining the arguments we want to use during model training or program running.
A typical choice is `argparse.ArgumentParser()`.

**Returns**
- None

---
### `save_json`(*obj*, *path*: str, *collapse_level*: Optional[int] = None)

Save an object (`obj`) into a json file with path (`path`) with an indent level of 2.
This funcitons makes the json file more readable by collapsing indent levels higher than `collapse_level`.
Will also altomatically create the directory to the path if it does not exist.

**Arguments**
- `obj`: The serializable objective to save into json file.
- `path`: Where to save the json object.
- `collapse_level`: From which level of the json tree does we stop appending new lines to each instance.  
For example, for a nested dict object: `{a:{b:{c:d}}}`, if `collapse_level`>3, the saved json would be:  
    ```json
    {
      "a": {
        "b": {
          "c": "d"
        }
      }
    }
    ```  
    If `collapse_level`=3, the result is  
    ```json  
    {
      "a": {
        "b": {"c": "d"}
      }
    }
    ```

**Returns**
- None