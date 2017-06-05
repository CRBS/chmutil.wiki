**mergetiles.py** merges images in a directory of **same size** into single image by taking maximum intensity found for each pixel. This tool is more built as an internal tool that is part of the pipeline to run CHM.

![merge tiles graphic](images/mergetiles.png)

**Basic command:**

```Bash
mergetiles.py <directory containing images> <output image file>
```

**Example usage:**

```Bash
mergetiles.py ./imagedir mergedimage.png
```

**For help run:**

```Bash
mergetiles.py --help
```