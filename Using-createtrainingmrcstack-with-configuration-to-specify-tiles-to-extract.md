[createtrainingmrcstack.py](createtrainingmrcstack.py) has an option **--useconfig** that allows caller to dictate the location on parent images where to extract tiles. This page describes how to alter a configuration file and use it to select certain tiles.

Example:

```Bash
createtrainingmrcstack.py ./images 1 result.mrc --useconfig tileconfig.config
```
