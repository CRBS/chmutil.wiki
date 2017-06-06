[mrc]: https://en.wikipedia.org/wiki/MRC_(file_format)
[imod]: http://bio3d.colorado.edu/imod/
[wget]: https://en.wikipedia.org/wiki/Wget

[createtrainingmrcstack.py](createtrainingmrcstack.py) has an option **--useconfig** that allows caller to dictate the location on parent images where to extract tiles. This page contains a tutorial on how to alter a configuration file and use it to select certain tiles.

Example:

```Bash
createtrainingmrcstack.py ./images 1 result.mrc --useconfig tileconfig.config
```

### Step 1 Download data

In this step we download an image file and a configuration file

### Step 2 alter configuration

### Step 3 run createtrainingmrcstack.py with custom configuration