[mrc]: https://en.wikipedia.org/wiki/MRC_(file_format)
[imod]: http://bio3d.colorado.edu/imod/
[wget]: https://en.wikipedia.org/wiki/Wget

[createtrainingmrcstack.py](createtrainingmrcstack.py) has an option **--useconfig** that allows caller to dictate the location on parent images where to extract tiles. This page contains a tutorial on how to alter a configuration file and use it to select certain tiles.

Example:

```Bash
createtrainingmrcstack.py ./images 3 result.mrc --useconfig tileconfig.config
```

Image to use:

![image of bubbles against backdrop of sky](images/bubbles_gray.png)

### Step 1 Download data

In this step we download an image file

```Bash
mkdir images
cd images
wget https://raw.githubusercontent.com/wiki/CRBS/chmutil/images/bubbles_gray.png
cd ..
```

### Step 2 Generate configuration file

When running **createtrainingmrcstack.py** in default mode, as seen below, the tool randomly picks tiles and outputs an [MRC][mrc] file and a tile configuration file. In the case below they will be named **result.mrc** and **result.mrc.tile.list.config**

```Bash
createtrainingmrcstack.py ./images 3 result.mrc
```

### Step 4 alter configuration file

Open the **result.mrc.tile.config** in an editor, 

The contents will look similar to the following:

```Bash

```

### Step 4 run createtrainingmrcstack.py with custom configuration

```Bash
createtrainingmrcstack.py ./images 1 result.mrc --useconfig my.tileconfig
```